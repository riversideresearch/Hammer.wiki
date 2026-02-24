# TFTP Error Message
This page is a subset of the [TFTP wiki](TFTP-Overview).

Here we will introduce and learn to parse error messages for TFTP.

---

### <p style="text-align: center;"><ins>**[RFC](https://www.rfc-editor.org/rfc/rfc1350) Definition**</ins></p>

  
 ``` 
    ------------------------------------------
    | 2 bytes |  2 bytes   | string | 1 byte |
    ------------------------------------------
    | Opcode  |  ErrorCode | ErrMsg |    0   |
    ------------------------------------------
 ```
 

Accoring to the RFC, a read and write request consists of 3 parts:
* A 2 byte op code which is equal to 5.
* An error Code which denotes the error, ranges from 0 to 7
* An error string which describes the error. Written in netascii
* A zero byte to terminate the string


---

### <p style="text-align: center;"><ins>**Creating the Parsers**</ins></p>

#### Op code

```c
    H_Rule(zbyt, h_int_range(h_uint8(), 5, 5));
```
Valid on a two byte value of 5, invalid in all other situations.

#### Error Code

```c
    H_RULE(errCode, h_int_range(h_uint16(), 0, 7));
```
A valid input for this parser is any 16 bits that has a value of 0 to 7. Anything else is invalid.

#### Zero Byte

```c
    H_Rule(zbyt, h_int_range(h_uint8(), 0, 0));
```

Will parse 8 bits looking for values from 0 to 0. If all 8 bits are 0 then we have a zero byte and the parse is succesful, otherwise fails.

#### Error Message

```c
    H_RULE(validChars, h_ch_range(' ', '~'));
    H_RULE(frmtChars, h_choice(h_ch_range('\x01','\x04'), 
        h_ch_range('\x09', '\x0D'), NULL));      
    H_RULE(errMsg, h_sequence(h_many1(h_choice(validChars, NULL)),  
        zbyt, NULL));
```
For setting up a set of parsers to parse this string, special characters, lower and captical letters, as well as characters related to formatting must all be taken into account.


#### Finalized Parser

Below is a parser for validating an Error Message packet

```c
    H_RULE(errPacket, h_sequence(opc, errCode, errMsg, NULL));
```
Next [TFTP Assembling The Parser](TFTP-Assemblind-the-Parser)

Previous [TFTP Data Parser](TFTP-dataparser)