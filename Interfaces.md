Interfaces define the protocol and data structure used to communicate between instances. A list of structures is used to define the data used in the interface protocols

## Interface Protocols
There are several interface types supported. The complete list can be found in the `schema.yaml`
### Control interface protocols
The four basic control interfaces are defined based on the direction of data transfer.

| Interface     | Data out | Data in  |
| ------------- | -------- | -------- |
| push_ack      | Yes      | No       |
| req_ack       | Yes      | Yes      |
| pop_ack       | No       | Yes      |
| notify_ack    | No       | No       |

### Other interface protocols

| Interface | Description      |
| --------- | ---------------- |
| rdy_vld   | Data transfer    |
| apb       | Standard APB interface, for register access etc |
| axi_read  | Standard AXI4 read |
| axi_write | Standard AXI4 write |
| status    | For non-transactional data |

## Data transfer
There are 4 types of data supported, indicated by the `structureType:`

| type   | Description   |
| ------ | ------------- |
|data_t  | outbound data |
|rdata_t | return data   |
|addr_t  | address       |
|strb_t  | strobe data   |


```yaml
interfaces:
  myFirstInterface:
    interfaceType: rdy_vld
    desc: "Replace this with your own definition"
    structures:
      - {structure: nestedSt, structureType: data_t}
```