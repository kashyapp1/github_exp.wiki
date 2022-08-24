# Arrays
An array is a collection of elements, all of the same type, and accessed using its name and one or more indices. Verilog 2001 required that the low and high array limits must be part of the array declaration. System Verilog has introduced the compact array declaration style, where just giving the array size along with the array name declaration is enough.

The below figure shows the different types of arrays used in System Verilog.
![arrays_sv](https://user-images.githubusercontent.com/110448056/186146778-a5174960-8e33-42df-845e-d1fd2bc1b1f3.png)

                                                      Fig.1 Types of arrays in SV

## Static Arrays(Fixed size arrays)
In fixed size array / Static arrays, array size will be constant throughout the simulation, Once the array is declared no need to create it. By default, the array will be initialized with value ‘0’. In this type of arrays memories will be occupied during compilation stage and we can't able rellocate the memories at run time.

Static arrays has two types: 1) Packed Arrays 2) Unpacked Arrays.

### Packed Arrays:
---
A packed array is one where the dimensions of the array is declared before the array name. 

**Note:-** It can be made of any single bit data types bit, logic and reg. we can't use multi bits data types for packed arrays.
 
**Syntax:-** <data_type> <dimensions (optional)> <array_name>

**Applications of packed arrays:**
They are used to store packet structures on which bit-select and part-select operations could be performed




