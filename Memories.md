# Overview
Memories are defined by data structure and number of rows and the block they belong in. Additionally the memory can be configured as FW accessible, addresses are automatically calculated based on Address map. Most of the keys are self explanatory.
# Keys
## memory:
To define the name the memory is accessed by
## block:
Which block contains the memory
## structure:
The structure used for every word line
## wordLines:
How many rows of the memory structure are contained
## addressStruct:
What structure or type is used to index into the memory rows
## regAccess:
Optional field (true|**false**) - defines if memory should consume address space and be accessible through the register interface.
## count:
Optional key defines arrays of memories
## offset:
Optional key allows modifying address generation in register space
## local:
Optional key (true|**false**) for memories that need to be in flops with fast array access
## memoryType:
Optional key to define memory (singlePort|**dualPort**|register) to define memory tpye

# Example
```yaml
memories:
  - {memory: myName, block: blockA, structure: aMemSt, wordLines: MEMORYA_WORDS, addressStruct: aMemAddrSt, regAccess: true, desc: "memory access from cpu"}
```
# SystemC APIs
The generators will instantiate a hwMemory object, as defined in [hwMemory.h](common/systemc/hwMemory.h). The memory can be accessing in several ways in the SystemC code.
```c++
template <class MEM_DATA>
class hwMemory : public memBase
{
public:
    hwMemory(const char * hierarchicalName_, const char * memName_, memories &memories_, uint64_t rows_, hwMemoryType memType_ = HWMEMORYTYPE_NORMAL);
    constexpr int _size(void);
    MEM_DATA& operator[] (uint64_t index);
    MEM_DATA read(uint64_t index);
    void write(uint64_t index, MEM_DATA val);
    void writeNoDelay(uint64_t index, MEM_DATA val);
    void setTimed(uint64_t nsec, timedDelayMode mode);
    MEM_DATA readRMW(uint64_t index, uint64_t magicNumber);
    void lock(uint64_t index, uint64_t magicNumber); 
    void writeRMW(uint64_t index, MEM_DATA val);
    void releaseRMW(uint64_t index);
    MEM_DATA * data(void); // return pointer to memory - not for model access
    std::string name(void); // get the memory name
    void configureSynch(std::string synchLockNameBase, std::function<std::string(const arraySynchRecord &value)> prt);
    void statusPrint(void);  // useful debug info on assert
}
```
 
## Untimed backdoor access
The bracket operators are available to directly access the memory. These are available for debug and logging purposes and should not be used for real model access
## read
Non-locking access to memory
## write
Non-locking access to memory
## readRMW
Perform read obtaining a row lock
## writeRMW
Perform write releasing row lock
## releaseRMW
Release row lock without write
## writeNoDelay
For datapath memories without any delay
## lock
Obtain a row lock
## configureSynch
configureSynch sets up the memory for locking access. A print function maybe setup to provide pretty output for the row access. This allows printing of the row being access with more meaningful information instead of just a row number.