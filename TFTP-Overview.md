# Example: TFTP (Trivial File Transport Protocol)
This example builds a complete parser for TFTP packets using the Hammer library. By the end you will have a working validator that accepts or rejects raw TFTP packets. 

A link to the RFC can be found [here](https://www.rfc-editor.org/rfc/rfc1350)

---

### <p style="text-align: center;"><ins>**TFTP Introduction**</ins></p>

This tutorial utilizes macros, if you're unfamiliar with Hammer macros, please refer to this [link](https://github.com/Lurk390/hammer-wiki/wiki/Hammer-Quick-Reference)

TFTP consists of 5 operations:

    Read Requests           (RRQ or rrq)
    Write Requests          (WRQ or wrq)
    Data steams             (data)
    Acknowledgements        (ACK or ack)
    Error messages          (Error)

Each operation corresponds to a specific definition for what a packet intends to do and how a packet might be formed.

These operation codes (op codes) are represented as two bytes of a packet, i.e. the first two bytes (16 bits) are dedicated to defining what a packets operation is.

Example: a rrq with an op code of 1 (\x00\x01) is distinct from an ack operation with an op code of 4 (\x00\x04)

The op code can be parsed using the below parser
```c
H_RULE(opc, h_int_range(h_uint16(), 1, 2));
```
This parser looks for a value within the range of the upper and lower bounds, in this case 2, within a defined range of unsigned 16 bits.

Once the operation of the packet is defined, packets become more varied. Below is a figure which shows each type of operation included in the TFTP RFC:

  ![Alt text](image.png)

  To learn more about how to parse each of the above messages, please follow the links below:
  1. [RRQ/WRQ](TFTP-readWritePacket)
  2. [DATA](TFTP-dataParser)
  3. [ACK](TFTP-ackPacket)
  4. [ERROR](TFTP-errorParser)

---

Next [RRQ/WRQ](TFTP-readWritePacket)

Previous [Examples Index](https://github.com/Lurk390/hammer-wiki/wiki/Examples)