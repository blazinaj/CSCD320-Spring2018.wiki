# Day 3
## Asymptotic Notation
- As the numbers of elements (n) tends towards infinity, what is the limit?
- Worst case time cost for insertion sort: T(n) = c1n^2 + c2n - c3 = THETA(n^2)
- Worse case time case for merge sort T(n) = ...

## Big O
- Definition of big-O
- big O of g (n) is the set of functions where there exists some constant c for all positive n such that there exists n such that f(n) is less than or equal to cg(n)
- big o of some function in this case g of n is defined as the set of functions such that fora function f of n there exists some positive constants c and n sub 0 such that for all n after that spot n sub zero f of n is less than or equal to g of n times some constant.
- f(n) <= cg(n)

## Big Omega
- Lower bound, opposite of Big-O
- lower bound captures the time complexity of an algo in the BEST CASE
- lower bound gives the HARDNESS of a problem
- "it is at least this difficult"
- f(n) > cg(n)

## Theta Notation
- the sandwhich of the upper and lower bounds
- two positive constants, 
- c1g(n) <= f(n) <= c2g(n)

Merge sort = big o big omega and theta are all the same
insertion sort = running time and worst case both the same

## Summary
- f(n) = o(g(n)) is like f(n) < g(n)
- f(n) = O(g(n)) is like f(n) <= g(n)
- f(n) = theta(g(n)) is like f(n) = g(n)
- f(n) = BIG OMEGA(g(n)) is like f(n) >= g(n)
- f(n) = small omega(g(n)) is like f(n) > g(n)

## Homework
- read chapter 4.1
- read chapter 4.2