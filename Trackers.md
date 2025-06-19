# Overview
Trackers are an optional feature intended to perform some error checking and provide additional debug information in the log. A tracker object is associated with specific system resources. For example, suppose a design accepts commands and those commands are managed using a tag such as `cmdId`. This 'cmdId' may be commonly used in control interfaces between various blocks in the design. Common in these types of use cases, 'cmdId' are allocate and deallocated in the system and reused many times. This can make debugging difficult with large log files. The tracker can be used to provide additional context information in the log as well as a unique configurable reference to a specific allocation of a given 'cmdId'. This make searching through log files much more practical. In addition, this value may be identified as a specific field within a structure, allowing interfaces to perform automated checking and to also print the additional logging context when passing through an interface

# C++ API's
Several API's exist (see [tracker.h](https://github.com/arch2code/arch2code/blob/main/common/systemc/tracker.h))
## Tracker creation
Trackers may be created with unique reference per tracker or the unique reference may be shared between multiple trackers. The shared use case can be useful when similar but different resources are used.
Allocation and deallocation is performed using a reference count scheme to deal with certain uses cases between RTL and SystemC
## Allocation
Note that in some use cases 
## Deallocation