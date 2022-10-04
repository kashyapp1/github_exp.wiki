# Implication Operator:
- If we want the sequence to be checked only after “a” is high, this can be achieved by using the implication operator. The implication is equivalent to an if-then structure. The left-hand side of the implication is called the “antecedent” and the right-hand side is called the “consequent.”

- It can be used only with property definitions not used with sequences.

- There are two types of implication operators:
1) Overlapped implication (|->)
2) Non-overlapped implication (|=>)

![implication](https://user-images.githubusercontent.com/110448056/193802210-e3e98236-bb66-457f-996f-e401f28752e4.png)

                                 Fig.1 Implication Operators in Assertions

## Overlapped implication:

* It is denoted by " |-> ".
* If there is a match on the antecedent, then the consequent expression is evaluated in the **same clock cycle**.

`example,`  
    `property p;`  
       `@(posedge clk) a |-> b;`  
    `endproperty`  
    `a: assert property(p);`  

In the above example when a is high on the positive edge of clock cycle then b will be evaluated and based on that assertion will be passed or fail. 














