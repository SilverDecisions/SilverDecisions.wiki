[**<** Back to **Decision tree model**](https://github.com/bkamins/SilverDecisions/wiki/Decision-tree-model)

In this section you will learn how to built, edit and interpret decision trees with SilverDecisions. You will also see how to change the diagram layout and other more advanced options. Finally, you will be guided through import and export options including saving the tree to disk in various formats and then loading it to the application again.

# Before you start

The application runs in the browser. Simply go to [SilverDecisions site](http://www.silverdecisions.pl/SilverDecisions.html) to run it.

The software was tested under Windows, Linux and OS X and should work on them. The default browser we develop for is Chrome, however it should also work under other major browsers (Firefox, Safari, Opera, IE, Edge). If you find a bug under your browser please file an [issue](https://github.com/bkamins/SilverDecisions/issues). Currently there are known problems with several functionalities on IE and Edge and we are working on them.

# How to edit the tree
Here we describe basic steps that lead to creation of  _A Simple Investment Decision Model_ tree presented at the beginning of this guide.

1. When you start the application the plotting canvas is empty.
2. Press right mouse button anywhere in the plotting canvas. The context menu will pop-up. Choose _Add Decision Node_ option. Note that context menu might be also opened by double-click anywhere on the canvas.
3. Observe that there are `!!` marks at top-right side of the decision node. This means that the tree is not proper (it is not allowed to have decision node without child nodes).
4. Select decision node by left-clicking on it. In left panel *Decision Node* dialog has appeared. Enter `Investment decision` text into it. Observe that you can press <kbd>Enter</kbd> after the word `Investment` to add a new line to the text.
5. Now we will add tree title. Left-click on `Details` option in left panel and write text `A Simple Investment Decision Model` in the title box. A title of the decision tree appears in plotting canvas. Observe that now the decision node we have edited became deselected and its properties dialog has disappeared from the left panel.
6. Now we want to add two chance nodes as children of the decision node. You can add the two child nodes by either left-clicking on the decision node again and pressing <kbd>Ctrl-Alt-C</kbd> twice or right clicking on the decision node and selecting _Add Chance Node_ option from the context menu.
7. Now that you know how to add and edit the nodes of the tree the last thing to learn is how to edit the edges. There are two ways to do it. Observe that now the decision node is still selected. Therefore in left panel you can notice the list of all edges coming out of it. You can edit their payoffs and labels. Type the label 'Company A' and the payoff '-100' in `Edge #1` boxes. Then complete the `Edge #2` boxes too. Note, that you may use <kbd>TAB</kbd> to move to the next box. The other way to edit edge properties is to simply left-click on the edge you want to edit. It then becomes highlighted and in a left panel an *Edge* dialog appears. The properties of this edge can be modified there.
8. Now you can finish creating the tree presented in this guide by adding the remaining terminal nodes and assigning proper values to the payoffs and probabilities of the edges.

This is all you have to know to start using SilverDecisions. You can learn all the advanced options of SilverDecisions by reading the descriptions below (there are a lot of options that speed up editing of the tree: copy/paste functionality, keyboard shortcuts, undo/redo, changing the look-and-feel of the tree, saving it as a JSON file or image, changing the layout of the tree etc.).

# How to read the output of the optimization of the tree

SilverDecisions supports 3 decision making rules, maximization of expected value of decisions is the default one.
When you look at the tree, if it is proper, the optimal path in the tree is highlighted in green by default. In our example above it is the upper branch.

Under each decision and chance node of the tree there is the number that represents the expected value of the payoff in this node. It is calculated by collecting all the expected values from the node's subtree assuming the optimal decision is taken. For instance in the leftmost decision node we have $25, which means that under the optimal decision we can expect to get this value in our problem. Similarly value of $90 under lower chance node means that the expected payoff from the subtree starting in this node is 90.

Terminal nodes are annotated in a bit different way. On their right there are two values: the higher is an aggregate *payoff* of the whole path of the tree starting from the root, that would be collected if we end up in a given node (e.g. look at the third node from the top on our example tree: $200 would be the payoff if one ends up in this node). The lower value is the probability that we will actually end up in this particular terminal node. For instance the probability of 0.00 in the third node from the top means this is not the optimal path (it will never be selected because the upper branch of the tree is preferred). On the other hand the probabilities in upper two terminal nodes are positive as they lay on the *optimal path*.

Finally, there are the values on the edges. They represent respectively the payoff of selecting the given edge and the probability that the edge will be selected from its parent node. In chance nodes this value can be edited. In decision nodes this value is a result of optimization.

**Notice**: If there are several branches coming out of a decision node that are equally good (have the same expected value) _all of them_ will be highlighted in green by default as optimal and _all of the edges_ coming out from this decision node that are on optimal path will have their probability set to 1.00.

# Decision making algorithms 

There are 3 decision making criteria available in SilverDecisions, which can be chosen in Toolbar `RULE` section. **Classic** is a default rule based on expected value maximization. Two additional available criteria are based on a pessimistic **maxi-min** approach (in each chance node the *lowest* payoff gets chosen) or optimistic **maxi-max** approach (in each chance node the *highest* payoff gets chosen). Below you will find 3 tree diagrams representing the same decision problem, but they were solved based on different algorithms. The first one from the left is a *classic* criterion solution, the tree in the middle got solved using *maxi-min* rule and the next one was solved using *maxi-max* rule. Optimal path was highlighted with blue.

<p align = "center"><img src="https://github.com/bkamins/SilverDecisions/wiki/porownanie.png"></p>

It is easy to notice, that the optimal path might be completely different depending on the chosen decision making criterion.

# How to change the layout of the tree?

Once you know how to built the tree and how to read it, it is time to take a look at the layout options.
There are three layout options on the right of the toolbar: `manual`, `tree` (default) and `cluster`. Click on the first one. Now, you are allowed to manually place the nodes. Just left-click on any node, hold the button and move that node. Then, let us try to change the position of the whole tree. Place the mouse cursor somewhere on the canvas, click and hold down the left button of the mouse to select the entire tree. When entire graph is selected the colors of its nodes get darker. Now just left-click on any node, hold the button and move the tree. Note that you are allowed to position the nodes and the tree only if `MANUAL` layout is selected. `TREE` and `CLUSTER` are automatic layouts of the tree nodes aligned respectively to the left or to the right. By changing the layout again to `TREE` or`CLUSTER` your decision tree will be automatically aligned again.

Some other layout options may be found on the left in `Layout` panel. You can change there the horizontal and vertical margin by simply left-clicking on the slider and moving it to the left or right. If you move the *horizontal margin* slider to the right you will see that the left canvas margin gets wider. Try moving the *vertical margin* slider to the right - see the top margin gets wider. Within layout panel *nodes' size* and *edges' slant* can be also controlled. By moving the *node size* slider you can scale the nodes and by moving the *edge slant* slider you may control the maximum slant for plotting the sloping part of the edge. For `TREE` and `CLUSTER` layout mode, you can also see tree high and width settings in `Layout` panel on the left.

Options regarding number formatting, currency type and colors can be found in [`SETTINGS`](#SETTINGS) panel in toolbar. 

# Tree export and import

First few toolbar actions correspond to creating new diagram (note that this option clears the whole diagram), opening an existing diagram or saving the current one. By clicking on `Open an existing diagram` you can load an already created tree from your disk. Note that only files saved in [JSON](https://en.wikipedia.org/wiki/JSON) format might be loaded to the application. To save your tree just click on `Save current diagram` option - the tree is then automatically saved to disk in JSON format to a download folder set in your browser. The next toolbar panel enables exporting the graphical diagram to [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics), [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) or [PDF](https://en.wikipedia.org/wiki/Portable_Document_Format) format. Note that tree is saved in tree metadata in its layout mode and with its layout parameters.

In this section you have learned how to work with SilverDecisions. For further detailed information about all the application options and functionality please read the descriptions below. 

[**>** Move on to **Actions supported by application**](https://github.com/bkamins/SilverDecisions/wiki/Actions-supported-by-application)

***
The project is developed at [Decision Support and Analysis Division](http://kolegia.sgh.waw.pl/pl/kae/struktura/ie/struktura/zwiad/Strony/default.aspx), [Warsaw School of Economics](http://www.sgh.waw.pl/en/Pages/default.aspx) as a part of [ROUTE-TO-PA Project](http://routetopa.eu/) that has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 645860.
<p align = "center"><img src="http://routetopa.eu/wp-content/uploads/2015/06/LogoRtPA-150.png" height="85"> <img src="http://routetopa.eu/wp-content/uploads/2015/06/120x80xeu-flag.jpg.pagespeed.ic.1Y-bLkcGFb@2x.jpg">  </p>
