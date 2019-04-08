# Day 1
## Recurrence
## Example: T(n) = 2T(n/2) + Theta(n)
- T(n) = Time cost for sorting n numbers
- T(n/2) = Time cost of the sub problem of sorting n/2 numbers
- Theta(n) = time cost for merging the results

## Inductive Proof
1. Base Case: when n = 1, the claim is true
2. Hypothesis: Assume n = k for some k >= 1
3. Inductive Step: When n = k + 1