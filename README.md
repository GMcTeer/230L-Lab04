Shaelynn Nixon & Gabriel McTeer 
# Lab 04 - SOP/POS and KMaps

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

Summarize your learnings from the lab here.

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?
They're able to go across edges since they are adjacent. The only way cells can be adjacent to each other is if only one variable changes. For example, 10 and 00 have a one bit difference so there cells can be grouped together.

### Why are the names Sum of Products and Products of Sums?
The name Sum of Products comes from the equation to find minterms(rows with output 1). We take the sum of each product of input variables to get the output, F. As for Products of Sums, we take the product of each sum of input variables to get F. This is the equation to find maxterms(rows with output 0). 

### Open the test.v file – how are we able to check that the signals match using XOR?a

We are able to check that the signal match using XOR since the output will be 0 if they are the same and 1 if they are different. This can be seen with the XOR truth table. From the code in the test.v, the ^ operator acts as an XOR. If led[0] ^ led[2] do not equal 0 then the test will fail since their signals do not match. 

if (led[0] ^ led[2] != 0) begin
            $display("Maxterm output does not match");
            fail = 1'b1;
            $finish;


