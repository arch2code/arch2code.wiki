# Overview
Trackers are an optional feature intended to perform some error checking and provide additional debug information in the log. A tracker object is associated with specific system resources. For example, suppose a design accepts commands and those commands are managed using a tag such as `cmdId`. This `cmdId` may be commonly used in control interfaces between various blocks in the design. Common in these types of use cases, `cmdId` are allocate and deallocated in the system and reused many times. An attempt to use a unallocated tag in an interface with a tracker enabled results in an error. A interface is tracker enabled if the structure associated with the interface has the `generator: tracker(xxx)` (where xxx is the tracker name) specified against the appropriate field.

As the tags are reused many times, it can make debugging difficult with large log files. The tracker can be used to provide additional context information in the log as well as a unique configurable reference to a specific allocation of a given `cmdId`. This make searching through log files much more practical. In addition, this value may be identified as a specific field within a structure, allowing interfaces to perform automated checking and to also print the additional logging context when passing through an interface

# C++ API's
Several API's exist (see [tracker.h](https://github.com/arch2code/arch2code/blob/main/common/systemc/tracker.h)). Most of these require the passing of a tag - ie the resource being tracked. System Verilog include file [tracker_api.sv](https://github.com/arch2code/arch2code/blob/main/common/systemVerilog/tracker_dpi.sv)
## Tracker creation
Trackers may be created with unique reference per tracker or the unique reference may be shared between multiple trackers. The shared use case can be useful when similar but different resources are used.
Allocation and deallocation is performed using a reference count scheme to deal with certain uses cases between RTL and SystemC
At tracker creation time a print function may be passed to the tracker to format the output.

Example tracker creation 
```c++
std::string cmdidPrt(int cmdid)
{
    std::stringstream ss;
    ss << "cmd:0x" << std::hex << std::setw(2) << std::setfill('0') << cmdid;
    return(ss.str());
}
std::string tagPrt(int tag)
{
    std::stringstream ss;
    ss << "tag:0x" << std::hex << std::setw(2) << std::setfill('0') << tag;
    return(ss.str());
}

int example(void)
{
    trackerCollection &trackers = trackerCollection::GetInstance();
    trackers.addTracker("cmd", std::make_shared<tracker<simpleString>> (10, "cmd", "C#", cmdidPrt));
    trackers.addTracker("tag", std::make_shared<tracker<simpleString>>(10, "tag", "T#", tagPrt));
    testController &controller = testController::GetInstance();
}

```

### tracker template structure type
At tracker creation time a data structure/class must be provided to the template. The only requirement of the provided class is that it has a 
`std::string prt(void)` method. `simpleString` is a basic class that provides the needed functionality and is ideal for many use cases. The examples provide some other examples.
## Tag Allocation
When the tracked resource is allocated in the system, the tracker must be informed. This can be done in System Verilog and SystemC
### SystemC Alloc
This is done using the `void alloc(const int tag, std::shared_ptr<T> element, const int useCount=2)` method.
### SystemVerilog Alloc
```systemverilog
import "DPI-C" function void tracker_alloc(string name, int tag, string trackerString);
```
## Tag Deallocation
### SystemC Dealloc
This is done using the `void dealloc(const int tag, const int useCount=2)` method.
### SystemVerilog Dealloc
```systemverilog
import "DPI-C" function void tracker_dealloc(string name, int tag);
```
## Example
```c++
void test(void) {
   tracker < simpleString > cmdTracker(std::static_pointer_cast< tracker < simpleString > >( trackerCollection::GetInstance().getTracker("cmd") ));
   cmdIdT cmdId = 0; // command tag we are allocating

   // note getTrackerRefCountDelta() make the refcount work in mixed RTL/SystemC use cases
   cmdTracker->alloc(cmdId, std::make_shared<simpleString>("Useful debug info")), getTrackerRefCountDelta());

   // do some stuff with the tag..

   // dealloc
   cmdTracker->dealloc(cmdId, getTrackerRefCountDelta());

}
```


# TrackerCollection
The trackerCollection is a way to manage trackers within a project and simplify the initialization at the use points, and enable simplify dump on assert or error exit. The trackerCollection is a singleton. The main api's are addTracker and getTracker.