# TFTP Data Message
This page is a subset of the [TFTP wiki](TFTP-Overview).

Here we will introduce and learn to parse the data messages for TFTP.

---

### <p style="text-align: center;"><ins>**[RFC](https://www.rfc-editor.org/rfc/rfc1350) Definition**</ins></p>

  
 ``` 
  -------------------------------
  | 2 bytes | 2 bytes | n bytes |
  ------------------------------- 
  | Opcode  | Block # | Data    |
  -------------------------------
```

* The op code is two bytes with a value of 3.
* A two byte block number field that begins incrementing at 1 with a max value of 65535
* A variable length data field that can range from 0 to 512 bytes
---

### <p style="text-align: center;"><ins>**Creating the Parsers**</ins></p>

#### Op code

```c
    H_Rule(zbyt, h_int_range(h_uint8(), 3, 3));
```
This parser looks for an op code value of only 3.

#### Block number 

```c
    H_RULE(blockNum, h_int_range(h_uint16(), 1, UINT16_MAX));
```
This parser validates that the block number is a value within the ranges of 1 and 65535.

#### n bytes

```c
    H_RULE(dataBytes, h_sequence(h_many(h_uint8()), h_end_p(), NULL));
```
Because the length of the data packet can be between 0 to 512 bytes, parsing must be handled in such a way where many sequences of 8 bits are parsed. **h_end_p()** is a no-argument parser that succeeds if there is no more input to parse. Essentially this dataBytes parser looks through the sequence until it ends and 

**THIS ABOVE SECTION IS NOT CORRECT AND NEEDS TO BE CHANGED POST BUG FIX**
 <p style="text-align: center;"><ins>bug description</ins></p>
 Currently this parser does not enforce the bounding restraint of being capped at 512 bits. A packet with more than 512 bits would pass this parser, which is incorrect and should be rejected instead.

#### Finalized Parser

Below is a parser for validating an TFTP Data packet

```c
    H_RULE(dataPacket, h_sequence(opc, blockNum, dataBytes, NULL));
```
Next [TFTP Acknowledgement Parser](TFTP-ackPacket)

Previous [TFTP Read/Write Parser](TFTP-readWritePacket)