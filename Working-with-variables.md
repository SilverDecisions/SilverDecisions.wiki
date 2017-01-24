Documentation under construction!

Functionality will be available in version 0.6.

You can use any expressions allowed by http://mathjs.org/ as code in SilverDecisions. The only restriction is that in payoffs and probability definitions assignment of variables is not allowed (it is allowed only in code blocks).

When `Recalculate` of variables is triggered  global variables and whole tree are recalculated using depth first search order with global scope as a root. Each code block is recalculated only once.

Expressions in nodes are evaluated in the following order way:
1) Scope is initialized as a deep copy of the parent scope
2) Code evaluation
3) Evaluation of 'numeric expressions' for each child edge (payoff, probability)

Steps 1 and 2 are performed only when `Recalculate` of code is triggered.

Variables are defined in closures defined by subtrees rooted in a given node. Global scope is outermost closure. In short this means that if you define or redefine variable in node `A` its value is visible only in this node and its children.

`Recalculate` is triggered when:
* Code dialog loses focus and code was changed;
* Variable definitions dialog is closed;
* When manual `Recalculation` button is pressed.

You can also define your own functions following http://mathjs.org/ standard. Functions are evaluated in their lexical scope. Lexical scoping means that if you have a following global definition:
```
a = 1
f() = a
```

and then in some node in the tree you write:
```
a = 10
b = f()
```
then in that node `a=10` but `b=1` because when `f()` is evaluated it used value of `a` from the scope where it is defined.

**It is strongly discouraged to define functions that modify variables like `f() = a[1] = a[1] + 1` when `a = [1,2]` (this way you could modify variables in payoff and probability definitions and SilverDecisions engine assumes that this not happen - see above description of node evaluation).**