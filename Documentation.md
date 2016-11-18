# Decision trees

Decision tree is a type of supervised learning model that uses a tree-shaped graph of decisions and their consequences. It is structured as a schematic, directed diagram within which one may investigate the sequence of actions/reactions in the decision problem and possible outcomes of choosing different options.

## Structure

Decision trees are produced by algorithms that identify various ways of splitting the data set into two or more homogeneous segments based on most significant differentiator in input variables. These segments form an inverted decision tree that illustrates every possible outcome of a decision. At the top of the tree there is a **root node** which represents entire data set. The root node gets divided into two or more sub-nodes in a process called **splitting**. Sub-nodes that splits into further sub-nodes are called **decision nodes**. **Terminal nodes** or **leaves** represents the nodes that do not split. Finally, **prunning** is a process of reducing the size of a tree by removing its sub-nodes. Each *decision node* represents the test on an attribute, each *branch* represents the the outcome of the test and each terminal node represents a decision. The paths from root to leaf represent **decision rules**.

Decision trees can be applied for both regression and classification problems. Decision trees with categorical target variable are called **classification trees** and those with continuous dependent variable are called **regression trees**.

## Decision tree algorithm
- stopping rule
- evaluation
- constraints on tree size
- tree pruning

## Advantages & disadvantages
### Advantages
- Decision trees are easy to understand and interpret. Their graphical representation is very intuitive and simple to explain.
- They are not influenced by outliers and missing values to a fair degree. They requires less data preparation compared to some other modeling techniques. 
- Decision trees are considered to be a non-parametric method, which means that they have no assumptions about the space distribution and the classifier structure.
- Nonlinear relationships between parameters do not affect tree performance
- They can be combined with other decision techniques.

### Disadvantages
- *Over-fitting* -  learning algorithm tend to create over-complex trees that do not generalize the data well
- *Instability* - even a small change in input data can cause large changes in the tree   


# Apllication requirements

# Application settings
- supported operating systems
- supported browser types (see issues)

# Starting the application

Simply go to the web site http://silverdecisions.pl/SilverDecisions.html

# Creating a decision tree


# Mouse actions:
- left mouse button: node selection
- right mouse button: context menu (adding/manipulating nodes)
- left mouse dbclick on a node: select a subtree

# Keyboard shortcuts
- Del: delete selected nodes
- Ctrl-C/X: copy/cut selected nodes
- Ctrl-V: paste copied nodes as a subtree of a selected node
- Ctrl-Y/Z: undo/redo
- Ctrl-Alt-D/C/T: add new Decision/Chance/Terminal subnode of a selected node

# Exporting decision tree (file, image)



