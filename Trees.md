https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG

Trees
There are two different types of trees that this tutorial will review:

Binary Trees
Binary Search Trees
We will review some common terminology that is shared amongst all of the trees and then dive into specifics of the different types.

Common Terminology
Node - a node is the individual item/data that make up the data structure.
Root - The root is the first/top Node in a tree
Left Child - The node that is positioned to the left of the root
Right Child - The node that is positioned to the right of the root
Edge - The edge in a tree is the link between two nodes
Leaf - A leaf is the node that does not contain either a left child or a right child node.
Height - The height of a tree is determined by the number of edges from the root to the bottommost node. 

ALGORITHM PreOrder(root)
{
	OUTPUT <-- root.Value

    if root.LeftChild is not NULL
        PreOrder(root.LeftChild)

    if root.RightChild is not NULL
        PreOrder(root.RightChild)
}

Preorder: A, B, D, E, C, F
Inorder: D, B, E, A, F, C
Postorder: D, E, B, F, C, A

Big O
The Big O time of an insertion an searching in a Binary tree will always be O(n).

This is because there is no structure or organization to a Binary Tree. In the worst case scenario, we will have to search the whole tree for the specified value, or the place where we want to insert a new node.

The Big O space for a node insertion using breadth first will be an O(w), with “w” being largest width of the tree. This is because at the worst case scenario, the queue will contain all of the nodes at the tree’s widest point. The maximum width, for a “perfect” binary tree, is 2^(H-1), where H is the height of the tree. Height can be calculated as lg n. Drawing a small example reveals the pattern very quickly.