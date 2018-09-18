# Trees
Why trees?
Ideal for representing hierarchies (/ˈhaɪəˌrɑː(r)ki/)  in a system.
Ex.: Decision trees, Expression trees, File system pathes

* Dynamic data structure (easy add\remove node)
* Structure conveys (provide\give) information

If you change structure, you've got all the kinds of trees (different organization of structure gives different kinds of trees):
* Root is the most important -> Heap
* Organized by character frequency -> Huffman tree
* Organized by node ordering -> Search tree

## Defenition of tree
* Single root
* Each node can have only 1 parent (except a root)
* No cycles in a tree (there can't be a loop)

## Binary tree
Restricts parents to have only 2 children.

Like Linked Lists. Trees have a "Linked Structure".
The tree itself only needs a root node (it's kind of Linked List only needs a head)

### 4 things for a binary tree node
* value
* parent
* left child 
* right child

P.S. general tree'll have a list of nodes

```
public class BinaryTree<E> {
  TreeNode<E> root;
  //more methods
}

public class TreeNode<E> {
  private E value;
  private TreeNode<E> parent;
  private TreeNode<E> left;
  private TreeNode<E> right;

  public TreeNode (E value, TreeNode<E> parent){
    this.value = value;
    this.parent = parent;
    //for your own clarity
    this.left = null;
    this.right = null;
  }

  public TreeNode<E> addLeftChild(E value){
    this.left = new TreeNode<E>(value, this);
    return this.left;
  }
}
```

