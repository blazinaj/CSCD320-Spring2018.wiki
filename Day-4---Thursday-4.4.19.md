# Day 4
## Divide and Conquer
- divide problem into sub problems
- `T(n) - AT(B)+C`
- A is number of sub problems, B is size of sub problems. C is work dividing and combining

## Merge Sort divide and conquer
- Divide : trivial
- Conquer: recursively merge sort both sub arrays
- Combine: linear time merge
  - `T(n) = 2T(n/2) + O(n)`
  - A is 2 sub problems
  - B is n/2 size
  - C is O(n)

## Binary search
- A number of sub problems is 1
- size is half (n/2)
- C = O(1) constant time
- Total time of O(log(n)) master method case 2
