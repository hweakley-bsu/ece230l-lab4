## Lab Group 45 - Hannah Weakley & Josh Johnson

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
We can go across the edges because of Gray coding, only one bit changes from the 00 column to the 10 column on the opposite side, and same for the rows.

### Why are the names Sum of Products and Products of Sums?
Because the sum of products consists of K-map groups of products that are then summed together and the product of sums consists of K-map groups of sums that are then multiplied (or AND-ed) together.

### Open the test.v file – how are we able to check that the signals match using XOR?
We can check that the signals match using XOR by comparing two signals to see if they are both on or both off.
Matching signals that are XOR-ed together will result in a 0 value, so an XOR between two signals that results in a 1 indicates an error. 
