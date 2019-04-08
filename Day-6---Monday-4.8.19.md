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

## Substitution Method
### Methodology
- The recurrence itself is an inductive definition of T(n)
- First make a guess of a non-inductive formula of T(n)
- Then prove whether the guess is correct or not

### Bad News
- How well we can guess is a critical step

## Master Method
### Form: T(n) = aT(n/b) + f(n) where a >= 1 and b > 1 are constants
- MUST BE POLYNOMIALLY LARGER SOMETHING OR OTHER
1. If f(n) = O(n^logb(a-e)) for some constant e > 0, then
T(n) = Theta(n^logb(a))
2. If f(n) = Theta(n^logb(a)), then
T(n) = Theta(n^logb(a) x log(n))
3. If (1) f(n) = Omega(n^logb(a+e)) for some constant e>0,
AND (2) af(n/b) <= cf(n) for some constant c < 1 and all sufficiently large n, then T(n) = Theta(f(n))

**Example of case 1:**
- Case 1 is upper bound, so it's Big O
- T(n) = 16T(n/4) + n
  - a = 16
  - b = 4
  - logb(a) = log4(16) = 2
  - f(n) = n
  - f(n) = O(n) = O(n^(2-1)) for e = 1
    - T(n) = theta(n^2)

**Example of case 2:**
- Case 2 is equal, so it's Theta
- T(n) = T(3n/4) + 2
  - a = 1
  - b = 4/3
  - logb(a) = log3/4(1) = 0
  - f(n) = 2
  - f(n) = 2 = theta(1) = theta(n^0)
    - T(n) = theta(log(n)) 

**Example of case 3:**
- T(n) = 3T(n/4) + nlog(n)
  - a = 3
  - b = 4
  - logb(a) = logb(3) (it is < 1)
  - f(n) = nlog(n)
  - f(n) = 
    - T(n) n= Theta(nlog(n))

## Simplified
T(n) = aT(n/b) + n^k where a >= 1 and b > 1 are constants
1. if a > b^k then: T(n) = Theta(n^logb(a))
2. if a = b^k then: T(n) = Theta(n^klog(n))
3. if a < b^k then: T(n) = Theta(n^k)