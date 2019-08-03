Depth feels really weird and I don't understand it, hoping to go in depth of the hows and why the data structure is read that way in class. 


Trees are great for ordering things hierarchically since they exist with a lot of parent child relationships. 
All Leaf-Lists are trees!!(linked-lists)

You can move nodes anywhere in a binary tree. It just comes down to what makes sense for organization. 

** Terms: 
* Leef: the node at the bottom of the tree that has no children. 
* Left-Child: A node that is a child on the left side. 
* Right-Child: A node that is a child on the right side.
* Height: The number of relationships from top to bottom. Or Edges on the way down. 
* Balanced: <= 1 edge difference in height. 

**Binary Search Tree:
*Rules: Left is left and right is right.
 
**Traversing a tree with Breadth:
* Enqueue the root
* Enqueue its children 
* Then dequeue the parent. 
Space: O(w) the width of the tree, or the number of leafs on the bottom. 
Time: o(n) the number of nodes on the tree. 

** Traversing a tree with Depth:
* Post-order: Starts at the bottom, checking the children of the parents on the way up. 
* In-order: Produces a sorted array. Starts at the top and goes to the bottom then back up, checking the children on the way up. 
