# uvm_comparer

* it's a standalone class used to set policy for doing comparisons and finds how miscompares are counted. every uvm object has compare() method which is performing the comparisons with other objects.

* An object can be passed to set parameters like depth of comparion, verbosity, max number of miscompares etc - an extra layer of flexibility.

* it also has a set of comparison methods for integers, string, real numbers and objects.

## Methods

Method | Description
-- | --
**compare_field** | Compares two integral values.
**compare_field_int** | This method is the same as compare_field except that the arguments are small integers, less than or equal to 64 bits.
**compare_field_real** | This method is the same as compare_field except that the arguments are real numbers.
**compare_object** | Compares two class objects using the policy knob to determine whether the comparison should be deep, shallow, or reference.
**compare_string** | Compares two string variables.
**print_msg** | Causes the error count to be incremented and the message, msg, to be appended to the miscompares string (a newline is used to separate messages)



