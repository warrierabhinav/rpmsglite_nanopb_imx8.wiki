Welcome to the rpmsglite_nanopb_imx8 wiki!


This whole stack overview's as the following below and this was developed by me while working with 
[Nymble - The future of eating is at home ](http://www.nymble.in/)


![](https://github.com/warrierabhinav/rpmsglite_nanopb_imx8/blob/master/boards/Nitrogen8m/rpmsglite_application/rpmsgliteprotobuff_main/images/HighLevelDesignRpmsglitenanopbstack%20(2).jpg)


This stack basically comprises of two things 


1)rpmsg lite bare-metal implementation using statically allocated memory for the imx8 Nitrogen8m Board


2)NanoPb (smaller footprint of protocol buffers for mcu's )



**Nanopb - Protocol Buffers for Embedded Systems**

Nanopb is a small code-size Protocol Buffers implementation in ansi C. It is especially suitable for use in microcontrollers, but fits any memory restricted system.

Homepage: https://jpa.kapsi.fi/nanopb/
Documentation: https://jpa.kapsi.fi/nanopb/docs/
Downloads: https://jpa.kapsi.fi/nanopb/download/
Forum: https://groups.google.com/forum/#!forum/nanopb
Using the nanopb library
To use the nanopb library, you need to do two things:

Compile your .proto files for nanopb, using protoc.
Include pb_encode.c, pb_decode.c and pb_common.c in your project.
The easiest way to get started is to study the project in "examples/simple". It contains a Makefile, which should work directly under most Linux systems. However, for any other kind of build system, see the manual steps in README.txt in that folder.

Using the Protocol Buffers compiler (protoc)
The nanopb generator is implemented as a plugin for the Google's own protoc compiler. This has the advantage that there is no need to reimplement the basic parsing of .proto files. However, it does mean that you need the Google's protobuf library in order to run the generator.

If you have downloaded a binary package for nanopb (either Windows, Linux or Mac OS X version), the protoc binary is included in the 'generator-bin' folder. In this case, you are ready to go. Simply run this command:

generator-bin/protoc --nanopb_out=. myprotocol.proto

However, if you are using a git checkout or a plain source distribution, you need to provide your own version of protoc and the Google's protobuf library. On Linux, the necessary packages are protobuf-compiler and python-protobuf. On Windows, you can either build Google's protobuf library from source or use one of the binary distributions of it. In either case, if you use a separate protoc, you need to manually give the path to nanopb generator:

protoc --plugin=protoc-gen-nanopb=nanopb/generator/protoc-gen-nanopb ...
Running the tests
If you want to perform further development of the nanopb core, or to verify its functionality using your compiler and platform, you'll want to run the test suite. The build rules for the test suite are implemented using Scons, so you need to have that installed (ex: sudo apt install scons on Ubuntu). To run the tests:

cd tests
scons
This will show the progress of various test cases. If the output does not end in an error, the test cases were successful.

Note: Mac OS X by default aliases 'clang' as 'gcc', while not actually supporting the same command line options as gcc does. To run tests on Mac OS X, use: "scons CC=clang CXX=clang". Same way can be used to run tests with different compilers on any platform.

Build systems and integration
Nanopb C code itself is designed to be portable and easy to build on any platform. Often the bigger hurdle is running the generator which takes in the .proto files and outputs .pb.c definitions.

There exist build rules for several systems:

Makefiles: extra/nanopb.mk, see examples/simple
CMake: extra/FindNanopb.cmake, see examples/cmake
SCons: tests/site_scons (generator only)
Bazel: BUILD in source root
PlatformIO: https://platformio.org/lib/show/431/Nanopb
And also integration to platform interfaces:

Arduino: http://platformio.org/lib/show/1385/nanopb-arduino


**RPMsg Messaging Protocol**
In asymmetric multiprocessor systems, the most common way for different cores to cooperate is to use a shared memory-based communication. There are many custom implementations, which means that the considered systems cannot be directly interconnected. Therefore, this document’s aim is to offer a standardization of this communication based on existing components (RPMsg, VirtIO).

Protocol Layers
The whole communication implementation can be separated in three different ISO/OSI layers - Transport, Media Access Control and Physical layer. Each of them can be implemented separately and for example multiple implementations of the Transport Layer can share the same implementation of the MAC Layer (VirtIO) and the Physical Layer. Each layer is described in following sections.


![](https://camo.githubusercontent.com/1a0b1d2a4295e76996c7011a341c9a8f2aa70df5/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f6f70656e616d705f6d73675f70726f746f636f6c5f6c61796572732e6a7067)





Message Protocol Layers

Physical Layer – Shared Memory
The solution proposed in this document requires only two basic hardware components - shared memory (accessible by both communicating sides) and inter-core interrupts (in a specific configuration optional). The minimum configuration requires one interrupt line per communicating core meaning two interrupts in total. This configuration is briefly presented in figure at the beginning of this section. It is to be noticed that no inter-core synchronization hardware element such as inter-core semaphore, inter-core queue or inter-core mutex is needed! This is thanks to the nature of the virtqueue, which uses single-writer-single-reader circular buffering. (As defined in next subsection)

In case the “used” and “avail” ring buffers have a bit set in their configuration flags field, the generation of interrupts can be completely suppressed - in such a configuration, the interrupts are not necessary. However both cores need to poll the “ring” and “used” ring buffers for new incoming messages, which may not be optimal.



![](https://camo.githubusercontent.com/af34dad9bbbcbd870667807ef79b53bcac696788/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7573655f6f665f7368617265645f6d656d2e6a7067)




Media Access Layer - VirtIO
This layer is the key part of the whole solution - thanks to this layer, there is no need for inter-core synchronization. This is achieved by a technique called single-writer single-reader circular buffering, which is a data structure enabling multiple asynchronous contexts to interchange data.




![](https://camo.githubusercontent.com/f3d5a01faaf50cc307cf893f7665dad01fab9be8/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e672e6a7067)




Vring   This technique is however applicable only in core-to-core configuration, not in core-to-multicore configuration, since in such a case, there would be multiple writers to the “IN” ring buffer. This would require a synchronization element, [such as a semaphore?], which is not desirable.




![](https://camo.githubusercontent.com/f3d5a01faaf50cc307cf893f7665dad01fab9be8/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e672e6a7067)




The above shown picture describes the vring component. Vring is composed of three elementary parts - buffer descriptor pool, the “available” ring buffer (or input ring buffer) and the “used” ring buffer (or free ring buffer). All three elements are physically stored in the shared memory.

Each buffer descriptor contains a 64-bit buffer address, which holds an address to a buffer stored in the shared memory (as seen physically by the “receiver” or host of this vring), its length as a 32-bit variable, 16-bit flags field and 16-bit link to the next buffer descriptor. The link is used to chain unused buffer descriptors and to chain descriptors, which have the F_NEXT bit set in the flags field to the next descriptor in the chain.

Vring Buffer Descriptor


![](https://camo.githubusercontent.com/13022379969741a52e157bfc2d84e410e7c0bf61/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e675f6275666665725f64657363726970746f722e6a7067)



The input ring buffer contains its own flags field, where only the 0th bit is used - if it is set, the “writer” side should not be notified, when the “reader” side consumes a buffer from the input or “avail” ring buffer. By default the bit is not set, so after the reader consumes a buffer, the writer should be notified by triggering an interrupt. The next field of the input ring buffer is the index of the head, which is updated by the writer, after a buffer index containing a new message is written in the ring[x] field.

Vring Buffer Descriptor Flags



![](https://camo.githubusercontent.com/fef278af73cf8b8a62cafbd609638e7143d2a1a7/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e675f6275666665725f64657363726970746f725f666c6167732e6a7067)




The last part of the vring is the “used” ring buffer. It contains also a flags field and only the 0th bit is used - if set, the writer side will not be notified when the reader updates the head index of this free ring buffer. The following picture shows the ring buffer structure. The used ring buffer differs from the avail ring buffer. For each entry, the length of the buffer is stored as well.

Vring Available Buffers 


![](https://camo.githubusercontent.com/035e1e9d1fc5a536f9726637243de0f9fd30144d/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e675f617661696c5f6275666665722e6a7067)





Vring Used Buffers

![]( https://camo.githubusercontent.com/abdbc5d6b7b1b4d4609e13877ce7a1db33630515/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e675f757365645f6275666665722e6a7067)



Both “used” and “avail” ring buffers have a flags field. Its purpose is mainly to tell the writer whether he should interrupt the other core when updating the head of the ring. The same bit is used for this purpose in both “used” and “avail” ring buffers:

Vring Available Buffers



![](https://camo.githubusercontent.com/c33dbb369a7bcf4aee20767bfa839239481f25a3/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e675f617661696c5f6275666665725f666c6167732e6a7067)


Flags Vring Used Buffers Flags


![](https://camo.githubusercontent.com/f769227cf17c4c75a52d73c2a8c0ed40f08b7918/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f7672696e675f757365645f6275666665725f666c6167732e6a7067)



Transport Layer - RPMsg
RPMsg Header Definition
Each RPMsg message is contained in a buffer, which is present in the shared memory. This buffer is pointed to by the address field of a buffer descriptor from vring’s buffer descriptor pool. The first 16 bytes of this buffer are used internally by the transport layer (RPMsg layer). The first word (32bits) is used as an address of the sender or source endpoint, next word is the address of the receiver or destination endpoint. There is a reserved field for alignment reasons (RPMsg header is thus 16 bytes aligned). Last two fields of the header are the length of the payload (16bit) and a 16-bit flags field. The reserved field is not used to transmit data between cores and can be used internally in the RPMsg implementation. The user payload follows the RPMsg header.


RPMsg Layout



![](https://camo.githubusercontent.com/02ecc3e09d8cc37a9ba19cd77e67a26fcf6df5fe/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f72706d73675f6d656d6f72795f6c61796f75742e6a7067)


Special consideration should be taken if an alignment greater than 16 bytes is required; however, this is not typical for a shared memory, which should be fast and is therefore often not cached (alignment greater than 8 bytes is not needed at all).

Flags Field
The flags field of the RPMsg header is currently unused by RPMsg and is reserved. Any propositions for what this field could be used for is welcome. It could be released for application use, but this can be considered as inconsistent - RPMsg header would not be aligned and the reserved field would be therefore useless.

RPMsg Header



![](https://camo.githubusercontent.com/2bcd842f59fd43d147300d77a94346a8ac2398e0/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f72706d73675f6865616465722e6a7067)





RPMsg Channel
Every remote core in RPMsg component is represented by RPMsg device that provides a communication channel between master and remote, hence RPMsg devices are also known as channels RPMsg channel is identified by the textual name and local (source) and destination address. The RPMsg framework keeps track of channels using their names.

RPMsg Endpoint
RPMsg endpoints provide logical connections on top of RPMsg channel. It allows the user to bind multiple rx callbacks on the same channel.

Every RPMsg endpoint has a unique src address and associated call back function. When an application creates an endpoint with the local address, all the further inbound messages with the destination address equal to local address of endpoint are routed to that callback function. Every channel has a default endpoint which enables applications to communicate without even creating new endpoints.

RPMsg Endpoints



![](https://camo.githubusercontent.com/def48ac55232bc8c2d6b7f08c274d2b2d328beda/687474703a2f2f6f70656e616d702e6769746875622e696f2f696d616765732f72706d73675f656e64706f696e74732e6a7067)



