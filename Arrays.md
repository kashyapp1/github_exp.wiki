# Arrays
An array is a collection of elements, all of the same type, and accessed using its name and one or more indices. Verilog 2001 required that the low and high array limits must be part of the array declaration. System Verilog has introduced the compact array declaration style, where just giving the array size along with the array name declaration is enough.

The below figure shows the different types of arrays used in System Verilog.
![arrays_sv](https://user-images.githubusercontent.com/110448056/186146778-a5174960-8e33-42df-845e-d1fd2bc1b1f3.png)

                                                      Fig.1 Types of arrays in SV

## Static Arrays(Fixed size arrays):
In fixed size array / Static arrays, array size will be constant throughout the simulation, Once the array is declared no need to create it. By default, the array will be initialized with value ‘0’. In this type of arrays memories will be occupied during compilation stage and we can't able rellocate the memories at run time.

Static arrays has two types: 1) Packed Arrays 2) Unpacked Arrays.

---

### Packed Arrays:
A packed array is one where the dimensions of the array is declared before the array name. In this multiple bits of array stored in one memory location.

**Note:-** It can be made of any single bit data types bit, logic and reg. we can't use multi bits data types for packed arrays.
 
**Syntax:-** <data_type> <dimensions (optional)> <array_name>

** Some Points about packed arrays:**

1) If a packed array is declared as signed, then the array viewed as a single vector shall be signed. The individual elements of the array are unsigned unless they are of a named type declared as signed.
2) The maximum size of a packed array can be limited, but shall be at least 65536 (2^16) bits.

**Applications of packed arrays:**

They are used to store packet structures on which bit-select and part-select operations could be performed.

---

### Unpacked Arrays:
A unpacked array is one where the dimensions of the array is declared after the array name. In this multiple bits will be stored in different memory locations.

**Syntax:-** <data_type> <array_name> <range>

**Some Points about unpacked arrays:**

1) They can be of any data type.
2) If an unpacked array is declared as signed, then this applies to the individual elements of the array, since the whole array cannot be viewed as a single vector.
3) The unpacked dimensions can be arranged in memory in any way that the simulator chooses – does not have to be contiguous.
4) They could be fixed-size arrays, dynamic arrays, associative arrays or queues.

**Applications of unpacked arrays:**

They are used to model Random Access Memories (RAMs), Read Only Memories (ROMs) and register files where one element is accessed at a time.

---

## Dynamic Arrays:
A dynamic array is an unpacked array whose size can be set or changed at run time. The space for a dynamic array does not exist until the array is explicitly created at run-time. 

**Syntax:-** <data_type> array_name []

**Some Points about unpacked arrays:**

1) The default size of an un-initialized dynamic array is 0.
2) Dynamic arrays support all variable data types as element types, including arrays.
3) An out-of-bound access in a dynamic array leads to a run-time error.

**Dynamic Arrays Methods cheat sheet:**

Sr No. | **Methods**         | **description**                                                                   | 
|:---|:------------------------------------------ | :-------------------------------------------------------------------------------------|
1|new [value] | Sets the size of a dynamic array and initializes its elements or changes the size of the array at run-time. If the value is zero, the array shall become empty. If the value is negative, then it is an error.   |       
2|int size() | The size() method returns the current size of a dynamic array or returns zero if the array has not been created| 
3|  void delete() | The delete() method empties the array, resulting in a zero-sized array|


**Applications of dynamic arrays:**

A dynamic array that can be allocated and re-sized during simulation will avoid this unnecessary memory allocation.

---

## Associative Arrays:








