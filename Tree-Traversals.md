# Traversals
Traversals - maze traversal, hedge maze (is an outdoor or labyrinth in which the walls or dividers between passages are made of vertical hedges.
Strategy - go untill hit a dead end, than retrace steps and try again.
Mazes benefit from "Depth First Traversals"

Ex. How closely are you connected with D (in a graph)
This problem benefits from "Breadth First Traversal". 

Bottom line: **Order we visit matters ans we'll make choices based on our needs.**

## Preorder traversal
Idea:
* Visit yourself
* Then visit all your left subtree
* Then visit all your right subtree
