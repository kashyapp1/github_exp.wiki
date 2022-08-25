# Arrays
An array is a collection of elements, all of the same type, and accessed using its name and one or more indices. Verilog 2001 required that the low and high array limits must be part of the array declaration. System Verilog has introduced the compact array declaration style, where just giving the array size along with the array name declaration is enough.

The below figure shows the different types of arrays used in System Verilog.
![arrays_sv](https://user-images.githubusercontent.com/110448056/186146778-a5174960-8e33-42df-845e-d1fd2bc1b1f3.png)

                                                     Fig.1 Types of arrays in SV

## Arrays cheat sheet

**Sr No.** | **Arrays Types**         | **Description**                                                                   | 
|---|------------------------------------------ | -------------------------------------------------------------------------------------|
1|Packed Array | Dimension of array declared before array name declaration |       
2|Unpacked Array | Dimension of the array declared after array name declaration | 
3|Dynamic Array | Memories will be allocated at run time |
4|Associative Array | Memories allocated only when it is used and any index type is used for indexing the array |

## Static Arrays(Fixed size arrays):
In fixed size array / Static arrays, array size will be constant throughout the simulation, Once the array is declared no need to create it. By default, the array will be initialized with value ‘0’. In this type of arrays memories will be occupied during compilation stage and we can't able to rellocate the memories at run time.

Static arrays has two types: 1) Packed Arrays 2) Unpacked Arrays.

---

### Packed Arrays:
A packed array is one where the dimensions of the array is declared before the array name. In this multiple bits of array stored in one memory location.

**Note:-** It can be made of any single bit data types bit, logic and reg. we can't use multi bits data types for packed arrays.
 
`Syntax:-`  [data_type] [dimensions] [array_name]

**Some Points about packed arrays:**

*  If a packed array is declared as signed, then the array viewed as a single vector shall be signed. The individual elements of the array are unsigned unless they are of a named type declared as signed.
* The maximum size of a packed array can be limited, but shall be at least 65536 (2^16) bits.

**Applications of packed arrays:**

They are used to store packet structures on which bit-select and part-select operations could be performed.

---

### Unpacked Arrays:
A unpacked array is one where the dimensions of the array is declared after the array name. In this multiple bits will be stored in different memory locations.

`Syntax:-`  [data_type] [array_name] [dimension]

**Some Points about unpacked arrays:**

* They can be of any data type.
* If an unpacked array is declared as signed, then this applies to the individual elements of the array, since the whole array cannot be viewed as a single vector.
* The unpacked dimensions can be arranged in memory in any way that the simulator chooses – does not have to be contiguous.
* They could be fixed-size arrays, dynamic arrays, associative arrays or queues.

**Applications of unpacked arrays:**

They are used to model Random Access Memories (RAMs), Read Only Memories (ROMs) and register files where one element is accessed at a time.

---

## Dynamic Arrays:
A dynamic array is an unpacked array whose size can be set or changed at run time. The space for a dynamic array does not exist until the array is explicitly created at run-time. 

`Syntax:-` <data_type> array_name []

**Some Points about unpacked arrays:**

* The default size of an un-initialized dynamic array is 0.
* Dynamic arrays support all variable data types as element types, including arrays.
* An out-of-bound access in a dynamic array leads to a run-time error.

**Dynamic Arrays Methods cheat sheet:**

Sr No. | **Methods**         | **description**                                                                   | 
|---|------------------------------------------ | -------------------------------------------------------------------------------------|
1|constructor new [value] | Sets the size of a dynamic array and initializes its elements or changes the size of the array at run-time. If the value is zero, the array shall become empty. If the value is negative, then it is an error.   |       
2|function int size() | The size() method returns the current size of a dynamic array or returns zero if the array has not been created| 
3|function void delete() | The delete() method empties the array, resulting in a zero-sized array|

                                Tabular.1. dynamic array methods


**Applications of dynamic arrays:**

A dynamic array that can be allocated and re-sized during simulation will avoid this unnecessary memory allocation.

---

## Associative Arrays:

An associative array is an unpacked array data-type. It does not have any storage allocated until it is used, and the index type used to access elements is not restricted to integers.

`Syntax:-` <data_type> array_name [index_type]

where, index type is any data type or it's wildcard "*".

**Some Points about unpacked arrays:**

* Associative array elements are unpacked.
* It can be stored by the simulator as a hash (lookup) table for extremely fast access of its elements. A hash table contains an array of groups of elements. A function called hash function generates a unique key to compute the index into this array, from which the correct array element value is obtained.
* Elements in an associative array can be accessed in a similar way as those in a one-dimensional array.
* If an attempt is made to read an invalid (non-existent) associative array entry, then the simulator will issue a warning and will return the value ‘x’ for a 4-state integral type or a value ‘0’ for a 2-state integral type.

**Associative Arrays Methods cheat sheet:**

Sr. No| Function | Description
|-- | -- | --
1|function int num () | Returns the number of entries in the associative array
2|function int size () | Also returns the number of entries, if empty 0 is returned
3|function void delete ([input index]) | index when specified deletes the entry at that index, else the whole array is deleted
4|function int exists (input index) | Checks whether an element exists at specified index; returns 1 if it does, else 0
5|function int first (ref index) | Assigns to the given index variable the value of the first index; returns 0 for empty array
6|function int last (ref index) | Assigns to given index variable the value of the last index; returns 0 for empty array
7|function int next (ref index) | Finds the smallest index whose value is greater than the given index
8|function int prev (ref index) | Finds the largest index whose value is smaller than the given index

                                  Tabular.2. associative arrays methods


**Applications of associative arrays:**

Associative arrays used to design Content Addressable Memories (CAMs). Random read or write tests for verification of memories could use associative arrays for storing data only for addresses which have been written. This would take up significantly much lesser memory than the entire array normally used in Verilog.

