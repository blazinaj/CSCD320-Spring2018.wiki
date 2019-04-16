# Day 12
## Balanced Binary Search Tree
1. AVL tree
2. red-black trees
3. 2-3-4 trees
4. B-Trees

## Red-black trees
- variation of binary search tree
- balanced: height is O(logn)
- elements
  - key
  - data
  - left
  - right
  - parent
  - color RED or BLACK
- all REAL nodes have 2 children
### nil
- use same nil pointer for each leaf node
- the parent of the root is nil
### properties
0. Binary Search Tree Property is Satisfied
1. Every node is either RED or BLACK
2. The Root is BLACK
3. Every leaf (t.nil) is BLACK
4. If a node is RED, then both its children are BLACK (no two reds in a row)
5. For each node, all paths to descendant leaves have the **same number** of BLACK nodes
  - no path can be more than twice as long as the shortest path

- Height of a node: the number of edges on the longest path to a leave
- black height of a node x: BH(X) is the number of black nodes (including nil) of the path from x to a leaf not counting x itself
![RB Tree Height Example](https://github.com/blazinaj/CSCD320-Spring2018/blob/master/black%20height.PNG)

claim: any node with height of h has BH >= h/2

## operations
### non-modifying O(logn)
- minimum
- maximum
- successor
- predecessor
- search
### modifying O(??)
- insert
- delete

## Insertion
- if we insert, 

## Deletion
- can delete a RED node no problem
- have to be careful deleting a BLACK node

## Tree restructering
### Rotation:
- 