**What is modport in interface?**
- Modport is used to groups and specifies the port directions to the wires/signals declared within the interface. modports are declared inside the interface with the keyword modport. 

**Characteristics of modports:**
* It can have, input, inout, output, and ref.
* By specifying the port directions, modport provides access restrictions.
* The Interface can have any number of modports, the wire declared in the interface can be grouped in many modports.
* We can't assign or drive the value of wire which is declared as modport input. it will give compilation error.

 