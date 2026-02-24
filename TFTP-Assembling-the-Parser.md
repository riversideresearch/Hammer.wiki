# Combining all TFTP Parasers
This page is a subset of the [TFTP wiki](TFTP-Overview).

Here we will introduce and learn to create our overall parser combinator.

---

Now that we've define all the smaller parts of what makes a valid TFTP parser, we can create a hammer function that combines them all together!

In our main.c file, we define a parser that when it receives a packet, it checks if it meets the criteria of any of our smaller defined parsers.

    HParser *Parser = h_choice(rrqwrqParser(), dataParser(), ackParser(), errpktParser(), NULL);

Now, we have a function that we can call where we can pass in an input packet as well as the packets length. We setup this input by defining a result parser and then setting that equal to our defined complete parser, our input which is an array, and the length of our input. we call the h_parse function here which is a function to call a parser that has been built over some piece of input (of known size).

Note: in the example and in the TFTP code, we have to subtract 1 from the inputLength value because in a zero byte is appended to a char array in C. This isn't native to the packet and would cause our parser to act in unintended ways. There are many ways to handle input, but this is the way I was testing with this TFTP parser.

Before seeing our results, we have to follow these steps to compile our code:

    open a terminal where your code is. (can be done by pressing ctrl + shift + ~ keys, or clicking on at the bottom)
    run: gcc -o tftp main.c -lhammer
        tftp is the name of our file, and -lhammer links hammer
    then run the file by typing "./tftp" without quotes in the terminal.

We can check the status of our result parser by using a conditional statement to determine whether or not it is a NULL value. If the value isn't null, the we have successfully parsed according to the constraints we've established in each part of our smaller parsers. We know which parser parsed correctly if we specifically know what information is being passed, in this case we know that it was a write packet that was passed and so it must have been our write request parser that handled the information correctly.

**next:**  [TFTP Exampeles and Testing](TFTP-examplesTesting)

**Previous:** [TFTP Error](TFTP-errorParser)