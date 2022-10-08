# Implication Operator
- If we want the sequence to be checked only after “a” is high, this can be achieved by using the implication operator. The implication is equivalent to an if-then structure.  
- The left-hand side of the implication is called the “antecedent” and the right-hand side is called the “consequent.”

- It can be used only with property definitions not used with sequences.

- There are two types of implication operators:
1) Overlapped implication (|->)
2) Non-overlapped implication (|=>)

![implication](https://user-images.githubusercontent.com/110448056/193802210-e3e98236-bb66-457f-996f-e401f28752e4.png)

                                 Fig.1 Implication Operators in Assertions

## 1.Overlapped Implication

- It is denoted by **|->**.
- If there is a match on the antecedent, then the consequent expression is evaluated in the **same clock cycle**.

**Syntax:-**  
`<Antecedent> |-> <Consequent>`

**Example:-**    
    `property p;`  
       `@(posedge clk) a |-> b;`  
    `endproperty`  
    `a: assert property(p);`  

In the above example when "a" is high on the positive edge of clock cycle then "b" will be evaluated and based on that assertion will be passed or fail.  

![OI](https://user-images.githubusercontent.com/113416660/194701363-d422f911-9f3e-45d5-9227-fc2f0c206c5c.png)

                       Fig.2 Overlapped Implication

**Code snippet:**

      module overlapped_assertion;
      bit clk,a,b,valid;
  
      always #5 clk = ~clk; //clock generation
  
      //generating 'a'
      initial begin
        valid=1; a=1; b=1;
       #15 a=1; b=0;
       #10 b=1;
       #10 b=0;
       #10 a=0; b=1;
        valid=0;
       #15 a=1; b=0;
       #100 $finish;
      end
     
      // property definition
      property p;
        @(posedge clk) valid |-> (a ##3 b);
      endproperty
 
     //calling assert property
       a_1: assert property(p)
         $info("pass");
         else
          $info("fail");
 
     endmodule

**Output:**

The below figure will shows the overlapped implication output. here, at 5ns first posedge comes and at that point valid and a both are high so it will check for b after 3 clock cycles at 35ns b is high so assertion passed if b is not high at that point then assertion is fail and this same process will be followed for other posedges till $finish is called.

![overlapped](https://user-images.githubusercontent.com/110448056/194708087-0b23cfc2-2dea-4d64-9602-b26f49b47d89.png)

                                    Fig.3 Output of overlapped implication
## Overlapped Implication Types:

### The implication with a fixed delay on the consequent
- Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” should be high after 2 clock cycles.
- Fixed delay can be denoted as `##n` here n will specify the time.  

**Syntax:-**  
`<Antecedent> |-> ##<value> <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk) a |-> ##2 b;`  
`endproperty`  
`a: assert property(p);`  

![Fixed_delay](https://user-images.githubusercontent.com/113416660/194690924-c2068c21-e138-4561-8c4b-8e5648dfed9d.png)

                 Fig.4 Fixed Delay  

### The implication with a sequence as an antecedent
- Below property checks that, if the sequence seq_1 is true on a given positive edge of the clock, then start checking the seq_2 (“d” should be low, 2 
  clock cycles after seq_1 is true).  

**Syntax:-**  
`<Sequence1> |-> <Sequence2>`  

**Example:-**  
`sequence seq_1; `  
`(a && b) ##1 c; `  
`endsequence `  

`sequence seq_2; `  
`##2 !d; `  
`endsequence `  

`property p;`  
 `@(posedge clk) seq_1 |-> seq_2; `  
`endpeoperty `  
`a: assert property(p);`  

### Timing windows in SVA Checkers
- Below property checks that, if signal “a” is high on a given positive clock edge, then within 1 to 3 clock cycles, the signal “b” should be high.  

**Syntax**  
`<Antecedent> |-> ##[1:<value>] <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk)`  
`a |-> ##[1:3] b;`  
`endproperty`  
`a: assert property(p);`  

![Timing_windows](https://user-images.githubusercontent.com/113416660/194699792-4b945e11-4859-4cd6-a76e-e6ed94604225.png)  

                Fig.4 Timing Window  

### Overlapping timing window
- Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” should be high in the same clock cycle or within 4 
  clock cycles.

**Syntax:-**  
`<Antecedent> |-> ##[0:<value>] <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk) `  
`a |-> ##[0:4] b;`  
`endproperty`  
`a: assert property(p);`  

![Overlapping_timing_window](https://user-images.githubusercontent.com/113416660/194700106-4dc0af64-3d93-4abf-b0ce-c0f836036316.png)

                Fig.5 Overlapping Timing Window

### Indefinite timing window
- The upper limit of the timing window specified in the right-hand side can be defined with a “$” sign which implies that there is no upper bound for 
  timing. This is called the “eventuality” operator. The checker will keep checking for a match until the end of the simulation.
- Below property checks that, if signal “a” is high on a given positive clock edge, then signal “b” will be high eventually starting from the next clock 
  cycle.

**Syntax:-**  
`<Antecedent> |-> ##[1:$] <Consequent>`  

**Example:-**  
`property p;`  
`@(posedge clk)`  
`a |-> ##[1:$] b;`  
`endproperty`  
`a: assert property(p);`   

![Indefinite_timing_window](https://user-images.githubusercontent.com/113416660/194702648-6cba6922-c4a2-49c0-bfd5-473307da558d.png)

                 Fig.6 Indefinite Timing Window  

## 2.Non-overlapped Implication:

- The non-overlapped implication is denoted by the symbol **|=>**.
- If there is a match on the antecedent, then the consequent expression is evaluated in the **next clock cycle**.

**Syntax:-**  
`<Antecedent> |=> <Consequent>`

**Example :-**  
`property p;`  
`@(posedge clk) a |=>b;  `  
`endproperty  `  
`a: assert property( p );`  

In the above example if signal “a” is high on a given positive clock edge, then signal “b” should be high on the next clock edge.  
 
![NOI](https://user-images.githubusercontent.com/113416660/194479830-28ba2119-5689-4dcd-8168-0a9997c03476.png)

                Fig.7 Non-Overlapped Implication

**Output:**

The below figure will shows the nonoverlapped implication output. here, at 5ns first posedge comes and at that point valid is high after one clock cycle at 15ns a is high so it will check for b after 3 clock cycles at 45ns b is high so assertion passed if b is not high at that point then assertion is fail and this same process will be followed for other posedges till $finish is called.

![nonoverlapped](https://user-images.githubusercontent.com/110448056/194708174-59eaaa82-9ee6-40e6-b751-2aab13c86927.png)

                                    Fig.3 Output of nonoverlapped implication


