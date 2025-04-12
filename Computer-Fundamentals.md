# Introduction
Class 2 Week 1 Notes

***

XOR gates can be reversed.
a+b=y
a=b+y

In a computer 0's and 1's represent low voltage and high voltage so 0 = ~0v and 1 = 5v.

One bit = 2 values = 2^1
Two bit = 4 values = 2^2
Four bit= 16 values = 2^4


**IP Adresses**
xxxx xxxx | xxxx xxxx | xxxx xxxx | xxxx xxxx 
* The digits on the left represent the network and the ones on the right represent the user. So you determine how many digits on the right to use depending on the number of computers on a network. 

For example: if you have 255 computers in a network you would use the first three sections for the network and the last section to represent the users on the network. 
* If you have more than 255 users you can take from the bits to the left. 

In this example the network is using the first 24 bits of the IP address so you would call it a /24 network. 
xxxx xxxx | xxxx xxxx | xxxx xxxx / xxxx xxxx 

If you had 256 users and you pulled from the bit on the left. You would have a /23 network. 
xxxx xxxx | xxxx xxxx | xxxx xxx /x | xxxx xxxx 

**HEXADECIMAL**
0 1 2 3 4
5 6 7 8 9
A B C D E
F

* 16 digits

**MEMORY**
* Registers are inside the CPU, they are the smallest but the fastest memory. 
* Hard Discs are a spinning disc, they store large amounts of data for a relatively low price, but are slow. 

Size of memory (smallest to largest):
* Register Memory (B)
* Cage Memory (MB)
* RAM (GB - most computers up to 64GB)
* Hard Disc (TB - up to 14 Terabytes)

Speed (fastest to slowest) and price (highest to lowest):
* Register Memory
* Cage Memory
* RAM
* Hard Disc

Register memory, cage memory, and RAM are _dynamic memory_ they get lost when the computer is shut off.
Hard Disc is _static memory_ it gets saved when the computer is shut off. 

Register memory and cage memory are internal.
RAM and hard disc are external. 


