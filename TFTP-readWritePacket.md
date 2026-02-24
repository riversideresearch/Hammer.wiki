# TFTP Read and Write Request
This page is a subset of the [TFTP wiki](TFTP-Overview).

Here we will introduce and learn to parse the read and write request messages for TFTP.

---

### <p style="text-align: center;"><ins>**[RFC](https://www.rfc-editor.org/rfc/rfc1350) Definition**</ins></p>

  
 ``` 
    --------------------------------------------------
    | 2 bytes |  string   | 1 byte | string | 1 byte |
    --------------------------------------------------
    | Opcode  |  Filename |   0    |  Mode  |   0    |
    --------------------------------------------------
 ```
 

According to the RFC, a read and write request consists of 3 parts:
* An op code
    * 2 bytes (16 bits) which are equal to either 1 or 2 depending of if the request is a read (1) or write (2).
* A file name
    * sequence of bytes which are variable in length
    * written in netascii
    * terminated by a zero byte (/x00)
* A mode string
    * Is equal to one of the following values: "netascii", "octet", "mail"
    * terminated by a zero byte (/x00)

All three of these sections must be valid for a RRQ/WRQ packet to be valid. So we'll need to write parsers to determine a valid op code, a valid file name, and a terminal byte.

---

### <p style="text-align: center;"><ins>**Creating the Parsers**</ins></p>

#### Zero Byte

```c
    H_Rule(zbyt, h_int_range(h_uint8(), 0, 0));
```

Above is a single line of Hammer code that will parse 8 bits looking for values from 0 to 0. If all 8 bits are 0 then we have a zero byte and the parse is successful.

#### File Name

A string of characters in more complex than a simple sequence of bits, so we break down a string and parse its components.

A file name for TFTP is a sequence of netascii bytes terminated by a zero byte. Here are the characters we expect to see in our strings

```c
    H_RULE(lcAlph, h_ch_range('a', 'z'));   // lower case letters
    H_RULE(ucAlph, h_ch_range('A', 'Z'));   // upper case letters
    H_RULE(numbers, h_ch_range('0', '9'));  // numbers
    //special chars that might be in a file name
    H_RULE(spclChars, h_choice(h_ch('.'), h_ch('_'), h_ch('/'),
                               h_ch('-'), h_ch(' '), NULL));
```

We can take the character parsers we just defined, and combine that with our previously constructed zero byte parser to create the filename parser

```c
    H_RULE(filename, h_sequence(h_many1(h_choice(lcAlph, ucAlph, 
       numbers, spclChars, NULL)), zbyt, NULL));
```

#### Mode String
A mode string has 3 possible values: "netascii", "octet", "mail". It is also terminated by a zero byte. In order to parse a specific string we can parse tokens to see if they match.

```c

    H_RULE(netascii, h_token("netascii", 8));
    H_RULE(octet, h_token("octet", 5));
    H_RULE(mail, h_token("mail", 4));
    H_RULE(mode, h_sequence(h_choice(netascii, octet, mail, NULL), 
        zbyt, NULL));

```

For parsing the tokens, we can simply enter the token string we want and then the length of the token inside of an *h_token* function. Then all 3 parsers are wrapped with a combinator.

#### Finalized Parser

Below is a parser for validating an TFTP RRQ/WRQ packet

```c
    H_RULE(rrqwrq, h_sequence(opc, filename, mode, NULL));
```
Next [TFTP Acknowledgement Parser](TFTP-ackPacket)

Previous [TFTP Overview](TFTP-Overview)