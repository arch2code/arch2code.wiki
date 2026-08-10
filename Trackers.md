# Overview

Trackers are an optional feature intended to perform error checking and to provide additional debug
information in the log. A tracker object is associated with a specific system resource.

Consider a design that accepts commands, where those commands are managed using a tag such as `cmdId`.
That `cmdId` may be used widely in control interfaces between blocks in the design. In such designs the
tags are typically allocated and deallocated, and therefore reused many times. An attempt to use an
unallocated tag on an interface with a tracker enabled results in an error.

An interface is tracker-enabled when the structure associated with the interface carries
`generator: tracker(xxx)` against the appropriate field, where `xxx` is the tracker name. See
[Low Level Architecture](2-Yaml-Low-Level-Arch).

Because tags are reused many times, debugging with large log files is difficult. A tracker provides
additional context information in the log, together with a unique, configurable reference to a specific
allocation of a given `cmdId`, which makes searching log files far more practical. That value may also be
identified as a specific field within a structure, allowing interfaces to perform automated checking and
to print the additional logging context as a transaction passes through an interface.

# Interface integration

| YAML | Effect |
| --- | --- |
| `generator: tracker(xxx)` on a structure field | Links the field to tracker `xxx`, enabling automated checking and contextual logging on interfaces carrying that structure |
| `generator: tracker(length)` on a structure field | The special length tracker, marking the field as a length field. Used by the `header_size` multi-cycle mode |
| `trackerType:` on an interface | Names the tracker for the interface. Optional where the tracker value comes from the header |
| `multiCycleMode: api_list_tracker` or `header_tracker` on an interface | Takes the multi-cycle length context from the tracker |
| `tracker:` on a connection | Declares that this interface sees the first or last use of a tag, so the interface manages the tracker rather than raising an error. Values are `alloc`, `dealloc`, `allocReq`, `deallocReq`, `allocAck`, `deallocAck` |

The connection-level `tracker:` key exists to automate the tracker where the hardware implementation
performs the allocation or deallocation.

# C++ APIs

Several APIs exist, defined in
[tracker.h](https://github.com/arch2code/arch2code/blob/main/common/systemc/tracker.h) and
[trackerBase.h](https://github.com/arch2code/arch2code/blob/main/common/systemc/trackerBase.h).
Most require the tag, that is the resource being tracked, to be passed. The SystemVerilog side is in
[tracker_dpi.sv](https://github.com/arch2code/arch2code/blob/main/common/systemVerilog/tracker_dpi.sv).

For the wider user-facing SystemC API, see `SYSTEMC_API_USER_REFERENCE.md` in the repository.

## Tracker creation

Trackers may be created with a unique reference per tracker, or the unique reference may be shared between
several trackers. The shared case is useful when similar but distinct resources are used.

Allocation and deallocation use a reference count scheme, in order to handle the mixed RTL and SystemC use
cases. At tracker creation time a print function may be passed, to format the output.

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

### Tracker template structure type

At tracker creation time a data structure or class must be provided to the template. The only requirement
of the provided class is that it has a `std::string prt(void)` method; this is enforced at compile time.
`simpleString` is a basic class that provides the needed functionality and is ideal for many use cases.
The examples provide further alternatives — see `examples/helloWorld/model/tagTrackers.h`, which defines
small per-resource information classes carrying the debug context to be printed.

## Tag allocation

When the tracked resource is allocated in the system, the tracker must be informed. This can be done from
SystemVerilog and from SystemC.

### SystemC allocation

```c++
void alloc(const int tag, std::shared_ptr<T> element, const int useCount=2);
```

### SystemVerilog allocation

```systemverilog
import "DPI-C" function void tracker_alloc(string name, int tag, string trackerString);
```

## Tag deallocation

### SystemC deallocation

```c++
void dealloc(const int tag, const int useCount=2);
```

### SystemVerilog deallocation

```systemverilog
import "DPI-C" function void tracker_dealloc(string name, int tag);
```

## Example

```c++
void test(void) {
   tracker < simpleString > cmdTracker(std::static_pointer_cast< tracker < simpleString > >( trackerCollection::GetInstance().getTracker("cmd") ));
   cmdIdT cmdId = 0; // command tag we are allocating

   // note getTrackerRefCountDelta() makes the reference count work in mixed RTL and SystemC use cases
   cmdTracker->alloc(cmdId, std::make_shared<simpleString>("Useful debug info"), getTrackerRefCountDelta());

   // do some work with the tag ...

   // deallocate
   cmdTracker->dealloc(cmdId, getTrackerRefCountDelta());
}
```

`getTrackerRefCountDelta()` is provided by `blockBase` and returns 2 in normal operation, or 1 in tandem
mode, where the reference count must be incremented and decremented by one rather than by two.

# trackerCollection

The `trackerCollection` manages the trackers within a project. It simplifies initialization at the point
of use, and enables a simple dump on assertion or error exit. It is a singleton, and its main APIs are
`addTracker` and `getTracker`:

```c++
void addTracker(const char* name_, std::shared_ptr<trackerBase> tracker);
std::shared_ptr<trackerBase> getTracker(const char* name_, bool noAssert=false);
```

The collection also exposes tag allocation and deallocation by tracker name, which is the entry point used
by the SystemVerilog DPI functions:

```c++
void alloc(const char* name, int tag, const char* thread_string);
void dealloc(const char* name, int tag);
```
