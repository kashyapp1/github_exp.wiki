YAML interface structure
All interface ports, transaction data, and configuration are declared and initialized with in the interface names in the interface YAML data structure.

template code:

 uvmf:  
 interfaces:  
 "interface_nameA"  
  properties  
  environments:  
 "env_nameA"  
  properties 
 "env_nameB"  
 properties  
JTAG interface block Diagram
Untitled Diagram (22)

YAML JTAG interface structure code snippet
 uvmf:
 #interface name
  interfaces:
  "jtag":
   clock: "clk"
   reset: "rst"
   reset_assertion_level: 'False'

  #port declaration
   ports:
   - name: "tck"
     dir: "output"
     width: "1"
   - name: "tms"
     dir: "output"
     width: "1"
   - name: "tdi"
     dir: "output"
     width: "1"
   - name: "tdo"
     dir: "input"
     width: "1"

 #transaction variables
  transaction_vars:
   - name: "tck"
     type: "output"
   - name: "tms"
     type: "output"
   - name: "tdi"
     type: "output"
   - name: "tdo"
     type: "input"

#congiguration variables
  config_vars:
   - name: "is_active"
     type: "bit"
     value: '1'
   - name: "no_of_slaves"
     type: "int"
     value: '1'
   - name: "has_coverage"
     type: "bit"
     value: '1'
The above code shows the code structure of the YAML JTAG interface structure it is found in the directory UVMF_JTAG with the file name jtag_interface.yaml

The Interface as the "jtag" namely it is used to hold the data information.
The clock and reset are used in the interface agent as 'clk' and 'rst' is a active low signal.
In the port declaration we declare the input and output signal of JTAG in perspective of Jtag_testbench
In transaction variable we can declare the signals that can used across any class it is like a transaction item
In configuration variable, we can declare the conditions, declare the no of slaves.


**Jtag Block Diagram :**

![jtag_diagram](https://user-images.githubusercontent.com/110448382/208283639-f5fb1eb6-9844-4dd0-87a7-997698d0ea74.png)

                                Figure : jtag block diagram

 ****Built-in Analysis Port****


Each UVMF agent contains an analysis_export named monitored_ap. Information observed during the protocol transfer by the monitor BFM are sent to the monitor class. The monitor class places the information within a UVM sequence item. The sequence item is then broadcasted from the agent’s
analysis_port named `monitored_ap.`