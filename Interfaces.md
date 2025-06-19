Interfaces define the protocol and data structure used to communicate between instances. A list of structures is used to define the data used in the interface protocols

# Interface Protocols
There are several interface types supported. The complete list can be found in the `schema.yaml`
## Control interface protocols
The four basic control interfaces are defined based on the direction of data transfer. These interfaces are blocking, requiring a request and response,  even if there is no data transfer. 

| Interface     | Data out | Data in  |
| ------------- | -------- | -------- |
| push_ack      | Yes      | No       |
| req_ack       | Yes      | Yes      |
| pop_ack       | No       | Yes      |
| notify_ack    | No       | No       |

### Timing
The handshake takes a clock cycle 

## Other interface protocols

| Interface | Description      |
| --------- | ---------------- |
| rdy_vld   | Data transfer. Data can be transferred every clock cycle |
| apb       | Standard APB interface, for register access etc |
| axi_read  | Standard AXI4 read |
| axi_write | Standard AXI4 write |
| status    | For non-transactional data |

# Data transfer
There are 4 types of data supported, indicated by the `structureType:`

| type   | Description   |
| ------ | ------------- |
|data_t  | outbound data |
|rdata_t | return data   |
|addr_t  | address       |
|strb_t  | strobe data   |

## Other optional fields
Other fields are interface-specific
## maxTransferSize
`maxTransferSize:` is used to provide architectural context to a data transfer interface and is supported by axi_read, axi_write and rdy_vld
## multiCycleMode
For modelling purposes, where multi-cycle interfaces are used for data transfer. The transfer still is transactional. This means the model needs to provide information on what the transaction is. This also effects (and reduces) logging output
### fixed_size
The transaction size is fixed based on maxTransferSize
### api_list_tracker
If a tracker is associated with an interface, the tracker can provide the length context
### api_list_size
The model provides a transaction-by-transaction size via the write API or the `push_context()` API on the read side. Note that both source and destination modelling code should provide the size for the transaction. Both sides provide this information as either end may be RTL not systemC. Note if not provided, it collapses to a clock-by-clock mode

# Example
```yaml
interfaces:
  myFirstInterface:
    interfaceType: rdy_vld
    desc: "Replace this with your own definition"
    structures:
      - {structure: nestedSt, structureType: data_t}
  axiDatapathWr:
    interfaceType: axi_write
    desc: "AXI Write interface for datapath"
    multiCycleMode: api_list_size
    maxTransferSize: 256 #for axi this is number of beats
    structures:
      - {structure: axiDataBusSt, structureType: data_t}
      - {structure: axiAddrSt,    structureType: addr_t}
      - {structure: axiStrobeSt,  structureType: strb_t}
```