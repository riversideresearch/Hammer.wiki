# TFTP Acknowledgement Packet
This page is a subset of the [TFTP wiki](TFTP-Overview).

Here we will introduce and learn to parse the acknowledgement packets for TFTP.

---

### <p style="text-align: center;"><ins>**[RFC](https://www.rfc-editor.org/rfc/rfc1350) Definition**</ins></p>

  
 ``` 
  ---------------------
  | 2 bytes | 2 bytes |
  ---------------------
  | Opcode  | Block # |
  ---------------------
```

* The op code is two bytes with a value of 4.
* A two byte block number field that ranges from 0 to a max value of 65535
---

### <p style="text-align: center;"><ins>**Creating the Parsers**</ins></p>

#### Op code

```c
    H_Rule(zbyt, h_int_range(h_uint8(), 4, 4));
```
This parser looks for an op code value of only 4.

#### Block number 

```c
    H_RULE(blockNum, h_int_range(h_uint16(), 0, UINT16_MAX));
```
This parser validates that the block number is a value within the ranges of 0 and 65535.


#### Finalized Parser

Below is a parser for validating an TFTP Data packet

```c
    H_RULE(dataPacket, h_sequence(opc, blockNum, NULL));
```
Next [TFTP Data Parser](TFTP-dataParser)

Previous [TFTP Read/Write Parser](TFTP-readWritePacket)