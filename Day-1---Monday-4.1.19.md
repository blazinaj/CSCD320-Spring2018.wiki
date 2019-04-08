# Day 1 - Monday
## Lab Day
- Fridays
## Grading
- Breakdown
  - 10% Quizzes
  - 30% Exams
  - 30% Homework
  - 30% Comprehensive Final Exam
- Exam Curve
  - TargetHigh + (( TargetHigh - TargetLow ) / ( ActualHigh - ActualLow )) * (YourScore - ActualHigh)
  - TargetHigh is usually ActualHigh (100%)
  - TargetLow is Mean-StdDev
## AutoGradr.com
- Code: XGOSP7
- Programming assignments
- In java it must be named `Main.java`
## Review
- Linked List
- Stacks
- Queues
- Recursion
- Complexity Analysis
- Binary Search Trees
- Heaps
## What is an algorithm?
- Any well defined computational procedure that takes a value or set of values as input and produces a value or st of values as an output
- A sequence of steps that transforms the input into the output
- A tool for solving well specified computational problems
- Input => ALGORITHM => Output
- A *correct* algorithm halts on an input and produces a correct output
## Judging quality or performance of an Algorithm
- Basic metrics:
  - Speed -> Time efficiency
  - Memory effeciency
## Learning Goals
- Complex data structures
  - Binary Search Trees
  - Balanced Binary Search Trees
  - B-trees
  - Binary heaps
  - Priority Queues
- Measuring performance
  - asymptotic notation
- Strategies for algorithm design and analyss
  - divide and conquer
  - greedy
  - backtracking
  - dynamic programming
- Graph Algorithms
  - graph search
  - minimum spanning tree
  - shortest paths

## Insertion Sort
### Input
- A sequence of n numbers, stored in an Array A.
### Output
- A permutation of A such that the numbers in the permutation are in ascending (or, non-decreasing) order
- The permutation is still stored in A
### Algorithmic Iddea
- Incrementally sort the first i numbers,
- When sorting the first i numbers, the first i-1 numbers are already sorted, so the ith number only needs to find it correct position in the first i-1 numbers
### Algorithm
```
// pseudo code
for j = 2 to n                                         c1    n
  key = A[j]                                           c2    n - 1
  // insert A[j] into the sorted sequence A[1 .. j-1]  0     n - 1
  i = j -1                                             c4    n - 1
  while i > 0 and A[i]                                 c5    sum(j = 2 to n) tj
    A[i + 1] = A[i] // Check this line Jacob           c6    sum(j = 2 to n) tj - 1
    i = i -1                                           c7    sum(j = 2 to n) tj - 1
  A[i + 1] = key                                       c8    n - 1
```
- Worst case it has to go through the whole thing every single time
- To find total time complexity
  - Multiply the constant time * the cost
  - Add those together
- Summation formula for sum of numbers from 1 to n
  - (2+n)(n-1)/2 - 2(n-1)
- Simplifies to 2n^2 + 4n - 5
- This is BIG-THETA(n^2)
  - This is the *Worst-Case* time complexity of the insertion sort algorithm
  - "It is on the order of n^2"
- Since Insertion Sort has two nested loops, with n steps, the worst case time complexity is n * n = n^2
## Measure speed of an algorithm
- How many constant time operations are executed?
- WHat is the worst case count?
  = Namely the worst case time complexity
- Constant time operations
  - add
  - sub