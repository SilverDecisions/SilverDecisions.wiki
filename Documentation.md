# Table of contents
1. [How to start using SilverDecisions?](https://github.com/bkamins/SilverDecisions/wiki/Documentation#1-how-to-start-using-silverdecisions)
2. [What is a decision tree?](https://github.com/bkamins/SilverDecisions/wiki/Documentation#2-what-is-a-decision-tree)
3. [Creating your first decision tree](https://github.com/bkamins/SilverDecisions/wiki/Documentation#3-creating-your-first-decision-tree)
4. [Basic actions supported by SilverDecisions](https://github.com/bkamins/SilverDecisions/wiki/Documentation#4-basic-actions-supported-by-silverdecisions)
5. [Actions in left panel](https://github.com/bkamins/SilverDecisions/wiki/Documentation#5-actions-in-left-panel)
6. [Toolbar actions](https://github.com/bkamins/SilverDecisions/wiki/Documentation#6-toolbar-actions)
7. [Application settings](https://github.com/bkamins/SilverDecisions/wiki/Documentation#7-application-settings)
8. [Linking to your decision tree](https://github.com/bkamins/SilverDecisions/wiki/Documentation#8-linking-to-your-decision-tree)
9. [Tips and tricks](https://github.com/bkamins/SilverDecisions/wiki/Documentation#9-tips-and-tricks)
10. [Known issues](https://github.com/bkamins/SilverDecisions/wiki/Documentation#10-known-issues)

# 1. How to start using SilverDecisions?
Go to http://www.silverdecisions.pl/ and Run the application.

To start creating the tree simply press right mouse button anywhere in the white plotting canvas. Choose *Add Decision Node* option from the context menu and you will see the first node on the canvas. Then add two *chance nodes* by right-clicking on the *decision node* and choosing *Add Chance Node* option from the context menu. Now you should see the following graph:

<p align = "center"><img src="https://github.com/bkamins/SilverDecisions/wiki/decisiontree@2016.11.20_23.47.33.png" height="160"></p>

In the next step try to add two *terminal nodes* for each chance node in an analogous way. When you finish, left-click on the first node - the `Decision node` dialog has appeared on the left. *Decision node* label, as well as *edges'* labels and payoffs may be changed there. Then left-click on any of the *chance nodes* to see its dialog on the left. Right now you can see a new option for edges to be changed: it's probability. The decision tree you have just created will find the optimal decision path as soon as all the necessary parameters are set.

Fully detailed guide on creating decision trees with SilverDecisions including some advanced options may be found further in this documentation.


# 2. What is a decision tree?

Sequentiality and uncertainty are inherent in practical decision making. The former means that decision makers have to consider multi-staged strategies, encompassing several actions following one another, rather than only a single action. The latter, that a decision makers' payoffs depend not only on actions but also on exogenous events (states of the world), which may often be perceived as random. The actions and reactions are usually intertwined, further complicating the picture. Decision trees are used as a model that helps to discover, understand and communicate the structure of such decision problems.

A simple decision tree created with SilverDecisions is presented below (you can run SilverDecisions file containing this tree [here](http://silverdecisions.pl/SilverDecisions.html?LOAD_SD_TREE_JSON=https://raw.githubusercontent.com/wiki/bkamins/SilverDecisions/decisiontree%402016.11.18_23.38.14.json)).

<p align = "center"><img src ="https://github.com/bkamins/SilverDecisions/wiki/decisiontree@2016.11.18_23.51.49.png">
</p>   

## Decision tree model

Decision tree model describes and visualizes a *sequential* decision problems under *uncertainty* in a tree-like diagram. This means that decision trees may be useful in such problems:
- the decision maker takes several actions following one another,
- the states of the world may differ based on the decisions that have already been made,
- some decisions may result in more accurate probability estimates of those states.

The tree-like diagram presents **possible decisions** to be made, **independent events** that may happen, and the **outcomes** associated with combinations of those decisions and events. There are two parameters that must be determined: **the probabilities of events** and **the values**. The former represents the probability that the specified state of world happens. As the possible states of world within one reaction are in fact competing events, the sum of their probabilities must be equal to 1. Then, *the values* stand for payoffs as the consequence of a decision or a state of world. It might be either profit or loss. Decision tree model includes one more concept: **expected value** (or expected utility). It is calculated as the probability-weighted average of the values for competing decision-and-event sets. Expected value indicates how much one may earn or loose by making optimal decisions (this means such decisions that maximize gains and minimize losses). Finally, *outcome associated with decisions and events* represents the total consequence of a set of decisions-and-events in the whole decision process. It might be interpreted as a decision maker's payoff - the result of both his decisions and the independent events that has occurred. 

Decision trees with their easy to interpret structure are excellent tools for decision analysis problems. They enable investigating the possible decision outcomes and they help to choose between certain courses of action. A main goal of decision tree model is to determine the best possible decision, which represents the highest payoff or the slightest loss. 

## Decision tree structure

Decision tree is constructed using a directed graph from left to right with set of nodes that split into three disjoint sets: 
- **decision nodes** - typically represented as squares, 
- **chance nodes** - represented as circles,
- **terminal nodes** - represented as triangles. 

The leftmost node is called **root node** and it is the first decision node (first red square from the left - see *A simple investment decision model* above). In *decision nodes* it is the decision maker who makes the choice, that is selects exactly one of the branches emanating from this decision node. Those **branches** represent the set of available decision alternatives (actions). In a *chance node* (yellow circles - a sample tree above) each of the edges stemming from it - a reaction - is selected randomly with a given probability of event. *Terminal nodes* (blue triangles on a sample tree above) represent the outcome of a sequence of actions/reactions from root node to that particular terminal node. Terminal node is the endpoint: no decisions can be made an no events may occur afterwards.

In SilverDecisions application the probabilities of events and the values associated with those events or decisions are defined in edges. Expected values calculated for every set of decisions-and-events are displayed in each decision/chance node, while terminal nodes show the outcomes and the probabilities that one end up in a specified terminal node. 

Note, that each edge is combined with two nodes: the one on the left, from which the edge comes out is called **parent node** and the second one on the right is called **child node**. **Subtree** is an another term associated with decision trees - it represents that part of the tree which starts in any child node and all together with its descendants form a subtree. For instance, the subtree staring in the root node is the entire tree.

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

# 3. Creating your first decision tree

In this section you will learn how to built, edit and interpret decision trees with SilverDecisions. You will also see how to change the diagram layout and other more advanced options. Finally, you will be guided through import and export options including saving the tree to disk in various formats and then loading it to the application again.

## Before you start

The application runs in the browser. Simply go to [SilverDecisions site](http://www.silverdecisions.pl/SilverDecisions.html) to run it.

The software was tested under Windows, Linux and OS X and should work on them. The default browser we develop for is Chrome, however it should also work under other major browsers (Firefox, Safari, Opera, IE, Edge). If you find a bug under your browser please file an [issue](https://github.com/bkamins/SilverDecisions/issues). Currently there are known problems with several functionalities on IE and Edge and we are working on them.

## How to edit the tree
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

## How to read the output of the optimization of the tree

SilverDecisions supports 3 decision making rules, maximization of expected value of decisions is the default one.
When you look at the tree, if it is proper, the optimal path in the tree is highlighted in green by default. In our example above it is the upper branch.

Under each decision and chance node of the tree there is the number that represents the expected value of the payoff in this node. It is calculated by collecting all the expected values from the node's subtree assuming the optimal decision is taken. For instance in the leftmost decision node we have $25, which means that under the optimal decision we can expect to get this value in our problem. Similarly value of $90 under lower chance node means that the expected payoff from the subtree starting in this node is 90.

Terminal nodes are annotated in a bit different way. On their right there are two values: the higher is an aggregate *payoff* of the whole path of the tree starting from the root, that would be collected if we end up in a given node (e.g. look at the third node from the top on our example tree: $200 would be the payoff if one ends up in this node). The lower value is the probability that we will actually end up in this particular terminal node. For instance the probability of 0.00 in the third node from the top means this is not the optimal path (it will never be selected because the upper branch of the tree is preferred). On the other hand the probabilities in upper two terminal nodes are positive as they lay on the *optimal path*.

Finally, there are the values on the edges. They represent respectively the payoff of selecting the given edge and the probability that the edge will be selected from its parent node. In chance nodes this value can be edited. In decision nodes this value is a result of optimization.

**Notice**: If there are several branches coming out of a decision node that are equally good (have the same expected value) _all of them_ will be highlighted in green by default as optimal and _all of the edges_ coming out from this decision node that are on optimal path will have their probability set to 1.00.

## Decision making algorithms 

There are 3 decision making criteria available in SilverDecisions, which can be chosen in Toolbar `RULE` section. **Classic** is a default rule based on expected value maximization. Two additional available criteria are based on a pessimistic **maxi-min** approach (in each chance node the *lowest* payoff gets chosen) or optimistic **maxi-max** approach (in each chance node the *highest* payoff gets chosen). Below you will find 3 tree diagrams representing the same decision problem, but they were solved based on different algorithms. The first one from the left is a *classic* criterion solution, the tree in the middle got solved using *maxi-min* rule and the next one was solved using *maxi-max* rule. Optimal path was highlighted with blue.

<p align = "center"><img src="https://github.com/bkamins/SilverDecisions/wiki/porownanie.png"></p>

It is easy to notice, that the optimal path might be completely different depending on the chosen decision making criterion.

## How to change the layout of the tree?

Once you know how to built the tree and how to read it, it is time to take a look at the layout options.
There are three layout options on the right of the toolbar: `manual`, `tree` (default) and `cluster`. Click on the first one. Now, you are allowed to manually place the nodes. Just left-click on any node, hold the button and move that node. Then, let us try to change the position of the whole tree. Place the mouse cursor somewhere on the canvas, click and hold down the left button of the mouse to select the entire tree. When entire graph is selected the colors of its nodes get darker. Now just left-click on any node, hold the button and move the tree. Note that you are allowed to position the nodes and the tree only if `MANUAL` layout is selected. `TREE` and `CLUSTER` are automatic layouts of the tree nodes aligned respectively to the left or to the right. By changing the layout again to `TREE` or`CLUSTER` your decision tree will be automatically aligned again.

Some other layout options may be found on the left in `Layout` panel. You can change there the horizontal and vertical margin by simply left-clicking on the slider and moving it to the left or right. If you move the *horizontal margin* slider to the right you will see that the left canvas margin gets wider. Try moving the *vertical margin* slider to the right - see the top margin gets wider. Within layout panel *nodes' size* and *edges' slant* can be also controlled. By moving the *node size* slider you can scale the nodes and by moving the *edge slant* slider you may control the maximum slant for plotting the sloping part of the edge. For `TREE` and `CLUSTER` layout mode, you can also see tree high and width settings in `Layout` panel on the left.

Options regarding number formatting, currency type and colors can be found in [`SETTINGS`](#SETTINGS) panel in toolbar. 

## Tree export and import

First few toolbar actions correspond to creating new diagram (note that this option clears the whole diagram), opening an existing diagram or saving the current one. By clicking on `Open an existing diagram` you can load an already created tree from your disk. Note that only files saved in [JSON](https://en.wikipedia.org/wiki/JSON) format might be loaded to the application. To save your tree just click on `Save current diagram` option - the tree is then automatically saved to disk in JSON format to a download folder set in your browser. The next toolbar panel enables exporting the graphical diagram to [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics), [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) or [PDF](https://en.wikipedia.org/wiki/Portable_Document_Format) format. Note that tree is saved in tree metadata in its layout mode and with its layout parameters.

In this section you have learned how to work with SilverDecisions. For further detailed information about all the application options and functionality please read the descriptions below. 

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)
   

# 4. Basic actions supported by SilverDecisions

### Mouse actions:
- **left mouse button**: node and edges selection (you can select multiple objects by left-clicking on the canvas and moving the mouse)
- **right mouse button**: context menu (adding/manipulating nodes, copy-paste, adding text box)
- **left mouse double click**:  context menu (adding/manipulating nodes, copy-paste, adding text box)

### Keyboard shortcuts
- **Del**: delete selected nodes
- **Ctrl-C/X**: copy/cut selected nodes
- **Ctrl-V**: paste copied nodes as a subtree of a selected node
- **Ctrl-Y/Z**: undo/redo
- **Ctrl-Alt-D/C/T**: add new Decision/Chance/Terminal subnode of a selected node

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

# 5. Actions in left panel

### Layout
- **Horizontal margin**: set margin from the left of the canvas of the diagram
- **Vertical margin**: set margin from the top of the canvas of the diagram
- **Node size**: set the scaling of the nodes
- **Edge slant (max)**: set the maximum slant for plotting the sloping part of the edge
- **Width**: horizontal separation of nodes of the tree (is shown only for `TREE` or `CLUSTER` layout mode)
- **Height**: vertical separation of nodes of the tree (is shown only for `TREE` or `CLUSTER` layout mode)

### Details
- **Title**: type the title for the diagram
- **Description**: type the description for the diagram - it is displayed right under the title in a smaller font size (can span multiple lines by pressing <kbd>enter</kbd>)

### Decision/Chance/Terminal Node
Is shown only if node is selected

#### Decision Node
- **Label**: type the *decision name*  (can span multiple lines by pressing <kbd>enter</kbd>)
- **Connections**: Labels and payoffs of specified edges *(is shown only if some edges emanate from the decision node)*

#### Chance Node
- **Label**: type the *event name*  (can span multiple lines by pressing <kbd>enter</kbd>)
- **Connections**: Labels, payoffs and probabilities of specified edges *(is shown only if some edges emanate from the chance node)*

#### Terminal Node
- **Label**: type the *endpoint name* (can span multiple lines by pressing <kbd>enter</kbd>)

### Edge
Is shown only if edge is selected
- **Label**: type *action name* or *reaction name*  (can span multiple lines by pressing <kbd>enter</kbd>)
- **Payoff**: type the value of specified action/reaction
- **Probability**: type the probability of specified reaction *(is shown only for chance nodes)*

### Floating text
Is shown only if floating text is selected. 
- **Text**: any text can be entered to this dialog. Note, that text can span multiple lines by pressing <kbd>enter</kbd>

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

# 6. Toolbar actions
- **New diagram**: clears canvas and starts an empty new diagram
- **Open existing diagram**: loads existing diagram from disk 
- **Save current diagram**: saves current diagram to disk
- **PNG**: saves current diagram in PNG format
- **SVG**: saves current diagram in SVG format
- **PDF**: saves current diagram in PDF format
- **MANUAL**: allow manual positioning of nodes of the tree
- **TREE**: default, automatic layout of nodes of the tree aligned to the left
- **CLUSTER**: automatic layout of nodes of the tree aligned to the right
- **RULE**: decision making criterion can be selected from the following ones:
  - **classic**:  expected value maximization rule
  - **maxi-min**: rule based on the worst-case scenario, pessimistic approach: in each chance node the lowest payoff gets chosen
  - **maxi-max**: rule based on the best possible scenario, optimistic approach: in each chance node the highest payoff gets chosen.
- **Undo**: undo last action
- **Redo**: redo action that was undone
- **Settings**: open diagram settings dialog box
- **About**: open dialog box containing concise information about SilverDecisions 

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)
   




# 7. Application settings
<a name="SETTINGS"></a>

### Language selection
Currently SilverDecisions is available in 2 languages: English and Polish. Language might be selected on the application [home page](http://www.silverdecisions.pl/).


### Settings panel overview

When you click `SETTINGS` button in the top right corner the following options are available:
- In `General` section font family and size as well as number format locale might be changed by typing values to suitable boxes. Try typing 'Arial black' to *font family* box and '9px' to *font size* box. See, the text on the tree has changed. *Number format locale* requires typing the *language tag* to adjust a desirable format. *Font weight* and *font size* might be changed by selecting one of the options from the context menu. 
- In the next two sections the `Payoff number format`and `Probability number format` may be adjusted, including *number style*, *fractions digits* or *color*. For payoffs you can additionally change *grouping separators* and *currency* options including the way currency is displayed (symbol/code/name). Probability numbers may be displayed as decimals or percentages in different size or color.
- `Node` part enables setting different graphical options for different nodes: decision ones, chance ones and terminal ones. Moreover, unique stroke width and color can be also adjusted for all the nodes on the optimal path.
- In `Edge` section analogous modifications can be made.
- `Diagram title` section includes the font, margin and subtitle options.
- `Other` options allow you to control how the tree is repainted (their main use is on system/browser configurations that have problems with correct handling of JavaScript repaint events)


### Choosing language locale for number formatting
In SilverDecisions number formatting is being configured by the choice of locales. More specifically 
[Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl#Locale_negotiation) object is used by the web browser to format numbers with a given locale. 
A full [reference for available locales](https://tools.ietf.org/html/rfc5646) and hence we provide a table below for your convenience

COUNTRY | LANGUAGE TAG | SAMPLE FORMATTING
:--------|:-------------:|:-------------:
United States (default setting) | `en` | 2,121,000.25
Germany | `de` | 2 121 000,25 
France | `fr` | 2 122 000,25
Ireland | `en-IE` | 2,121,000.25
Italy | `it` | 2.121.000,25
Netherlands | `nl`| 2.121.000,25
Russian Federation | `ru` | 2 121 000,25
Poland | `pl` | 2 121 000,25
United Kingdom | `en-UK` | 2,121,000.25

Please note that currency formatting must be configure independently of the chosen language tag. 
Moreover, *number format locale* settings refer only to text format displayed on the tree graph. In the left panel a dot `.` is an expected decimal separator regardless chosen standard locales.   

### Floating text
Notes on the diagram can be made in floating text boxes, which may be added by selecting an appropriate option from the left-click context menu. Text can span multiple lines by pressing <kbd>enter</kbd> and the text box can be placed anywhere in the canvas. Note, that text field can be selected only by clicking on it (region selection is not supported as well as it is not possible to select nodes AND text fields). Moreover, copy/paste of text fields is not supported too.

## Settings panel
###General
- **Font family**: typeface that will be applied to the text (on the diagram and in title/subtitle), *sans-serif* by default
- **Font size**: size of the whole text on the diagram, *12px* by default
- **Font weight**: 4 options may be chosen from the context menu: *normal* (default), *bold*, *lighter* and *bolder*
- **Font style**: 3 options may be chosen from the context menu: *normal (default), *italic* and *oblique*
- **Number format locale**: to adjust a given language format, *language tag* must be used - *en* is defaulted   

###Payoff number format
- **Style**: *currency* (default) or *decimal* can be chosen
- **Currency display**: currency *symbol* (default), *code* or *name* can be chosen
- **Currency**: a specified currency may be set by typing the currency code, *USD* by default (other typical currency codes are e.g.: *EUR*, *JPY*, *RUB*, *PLN*); display of currency symbol depends on chosen language locale
- **Minimum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *0* by default
- **Maximum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *2* by default
- **Use grouping separators**: to remove the thousands separators just uncheck the box  

###Probability number format
- **Style**: *decimal* (default) or *percent* may be chosen from the context menu
- **Minimum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *2* by default
- **Maximum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *3* by default
- **Font size**: probability number font size may be set in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
- **Color**: probability number color can be chosen by clicking on the color stripe, *blue* by default

###Node
- **Stroke width**: stroke width settings for all the nodes that do not lay on an optimal path, *1px* by default
- **Optimal**
  - Stroke width: stroke width settings for all the nodes that belong to an optimal path, *1.5px* by default 
  - Color: color settings for all the nodes' strokes that belong to an optimal path, *green* by default
- **Label**
  - Label font size: labels font size settings for all the nodes in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Label color: nodes' labels color, *black* by default
- **Payoff**
  - Font size: payoff font size settings for all the nodes' in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Color:  font color for positive payoffs in nodes, *green* by default
  - Negative color: font color for negative payoffs in nodes, *red* by default
- **Decision node**
  - Fill color: fill color for decision nodes, *red* by default
  - Stroke color: stroke color for decision nodes, *brown* by default. Note that stroke color for optimal path might differ in the accordance with *optimal node* settings
  - Selected fill color: fill color for selected decision nodes, *dark red* by default
- **Chance node**
  - Fill color: fill color for chance nodes, *yellow* by default
  - Stroke color: stroke color for chance nodes, *dark green* by default. Note that stroke color for optimal path might differ in the accordance with *optimal node* settings
  - Selected fill color: fill color for selected chance nodes, *dark yellow* by default
- **Terminal node**
  - Fill color: fill color for terminal nodes, *light green* by default
  - Stroke color: stroke color for terminal nodes, black by default. Note that stroke color for optimal path might differ in the accordance with *optimal node* settings
  - Selected fill color: fill color for selected terminal nodes, *dark green* by default
  - Payoff
    - Font size: font size for terminal nodes' payoffs in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
    - Color:  font color for positive payoffs in terminal nodes, *black* by default.
    - Negative color: font color for negative payoffs in nodes, *red* by default.

###Edge
- **Color**: color for all the edges, *black* by default. Note that optimal edges' color might be different
- **Stroke width**: edge width settings, *1.5* by default. Note that optimal edges' width might be different
- **Optimal**
  - Stroke width: optimal edges width settings, *2.4* by default
  - Color: optimal edges color settings, *green* by default   
- **Selected**
  - Stroke width: selected edges width settings, *2.4* by default
  - Color: selected edges color settings, *blue* by default
- **Label**
  - Font size: font size for edges' labels in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Color: color for edges' labels, *black* by default
- **Payoff**
  - Font size: font size for edges' payoffs in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Color: color for positive edges' payoffs, *black* by default
  - Negative color: color for negative edges' payoffs, *red* by default

###Diagram title
- **Font size**: title font size, *16px* by default
- **Font weight**: 4 options may be chosen from the context menu: *normal*, *bold* (default), *lighter* and *bolder*
- **Font style**: 3 options may be chosen from the context menu: *normal* (default), *italic* and *oblique*
- **Color**: title color, black by default
- **Margin**
  - Top: top margin settings, *15* by default
  - Bottom: bottom margin settings, *10* by default
- **Subtitle (diagram description)**
  - Show: to hide diagram description just uncheck the box
  - Font size: subtitle font size, *12px* by default
  - Font weight: 4 options may be chosen from the context menu: *normal*, *bold* (default), *lighter* and *bolder*
  - Font style: 3 options may be chosen from the context menu: *normal* (default), *italic* and *oblique*
  - Color: subtitle color settings, *black* by default
  - Margin top: margin between a title and a subtitle, *5* by default

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

# 8. Linking to your decision tree

SilverDecisions provides a mechanism to share your decision tree with others through an interactive link. Please look at the examples below:
 - open an editable tree [click](http://www.silverdecisions.pl/SilverDecisions.html?LOAD_SD_TREE_JSON=https://raw.githubusercontent.com/wiki/bkamins/SilverDecisions/examples/decisiontree@2016.11.20_12.25.44.json)
 - open a read-only (i.e. not editable) tree [click](http://www.silverdecisions.pl/SilverDecisions.html?LOAD_SD_TREE_JSON=https://raw.githubusercontent.com/wiki/bkamins/SilverDecisions/examples/decisiontree@2016.11.20_12.25.44.json&readonly=True)


In order to accomplish such functionality the following steps need to be taken:
 - create a decision tree
 - export the decision tree as JSON file (use `Save current diagram` option)
 - upload the JSON file to the Internet. In this example let's assume that the uploaded tree is available at `http://mydomain.com/trees/tree.json`
 - Construct a link with the following parts: 
    - `http://www.silverdecisions.pl/SilverDecisions.html`
    - `?LOAD_SD_TREE_JSON=`
    - address to the JSON file (e.g. `http://mydomain.com/trees/tree.json`)

Finally, the link should look following:

`http://www.silverdecisions.pl/SilverDecisions.html?LOAD_SD_TREE_JSON=http://mydomain.com/trees/tree.json`

Now the link can be shared with other people interested in the same decision tree. 

If you want the link to be read-only append it with `&readonly=True`. In the above example the link will look following:

`http://www.silverdecisions.pl/SilverDecisions.html?LOAD_SD_TREE_JSON=http://mydomain.com/trees/tree.json&readonly=True`

Please note that while user can edit the tree, they cannot save it on your web page. They can only save the tree locally on their computers. If they want to share it with others, they again need to follow the steps above (i.e. upload the file to some hosting website and construct the link again). 

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

# 9. Tips and tricks

### Mobile/Tablet support
SilverDecisions mobile/tablet functionality was tested on Chrome and it should work on it properly. 
Please mind the following functionality disparities between PC and mobile/tablet touch activities:
- **Long press** on the canvas: open context menu (corresponds to **double left-click**/**right click** on PC)
- **Double tapping** anywhere on the canvas/on the left panel/on the toolbar: zoom
- **Long press and move**: selection brush (corresponds to region selection)
- **Multitouch**: zoom. Please note, that when multitouch pinch is detected, selection brush gets disabled for a moment. Then it is possible to scroll or zoom the canvas.
- **Tap and move**: scrolling. Please note that paning/scrolling the canvas is possible only when selection brush is disabled. It is marked with pop-up warining in the top left corner of the canvas.

### Important note about saving files

**Note** that trees are saved in tree metadata with their layout mode and options. All the files are saved/exported to the default downloads repository set in your browser.

#### File name
Saving diagram and export to PNG/SVG/PDF use default browser settings for saving files. The default saved file name format is `decisiontree@YYYY.MM.DD_HH.MM.SS.[JSON|PNG|SVG|PDF]`. If you want to change this name (_save as_ action) you have to adjust settings of your browser, e.g.:
- Google Chrome: go to *Settings/Advanced settings/Downloads section* - box `Ask where to save each file before downloading` must be checked
- Mozilla Firefox: go to *Options/General/Downloads section* and check the box `Always ask me where to save files` 
- Microsoft Edge: go to *Settings/Advanced settings/Downloads section* and check the box `Ask me what to do before each download`

The diagram name may be changed when `File download` dialog box appears after clicking on `save` button.

#### PNG/SVG/PDF export format
- SVG is a recommended export format as it guarantees exactly the same image as seen in the browser and the fastest way of export. 
- PDF export is performed via [external converter](http://export.highcharts.com). It is not guaranteed that exported diagram looks exactly the same like in the browser: fonts which are **not** on PDF renderer server will **not** be substituted by alternatives in exported PDF file.
- Export preserves selection: if the nodes or edges are selected at the time of exporting the diagram, they will also look like selected in the exported file. 


### Error control
- Parent nodes (decision nodes or chance nodes) without child nodes are marked with `!!`. This sign means, that the subsequent (child) nodes should be added.
- Chance nodes with probabilities which do not sum up to 1 are also marked with `!!`.
- Wrong number format: if the number in an input field is put in a wrong format (e.g. negative probability value or empty field left), red underline in input field appears, but no other error is shown globally. Note that after exiting the node edition dialog, the last correct value (the one before the error) is retained.
- Errors within settings panel are not signified at all. If one puts a wrong value in any of settings' fields, it is silently replaced by default value or last correct value. Therefore, before making any settings' changes, make sure they are correct.

### Selecting, copying and pasting the nodes
- It is possible to move the whole tree or any of its nodes by simply selecting them and moving the mouse coursor.
- To copy or paste the nodes you can use key shortcuts (`ctrl+c`/`ctrl+v`) or choose corresponding options from the right-click mouse context menu.
- Any selected node gets copied along with all its subsequent nodes. This means that by copying any parent node, a whole its subtree gets copied. 
- It is possible to copy and paste multiple disconnected subtrees.
- Any selected nodes or subtrees can be copied both to canvas (as single nodes/subtrees) or to diagram structure. To paste copied nodes to canvas just right-click anywhere on the canvas (nodes get deselected) and choose *paste* option from the left-click context menu. Please note that `ctr+v` key shortcut works only for pasting the nodes/subtrees to any part of the tree graph. To do it, just select an appropriate node and click *paste* or press `ctrl+v`. Copied subtree should be added to this node.

### Other tips & tricks
- By default the diagram has a `TREE` layout. It is recommended to construct and develop the tree in this layout. In turn `MANUAL` layout is preferred when final corrections are made.
- To add subsequent chance/decision nodes, one may right-click on the node and select a suitable option from the context menu or alternatively left-click on the node and use <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>c</kbd> *for chance node* or <kbd>d</kbd> *for decision node* key shortcuts, what speeds up editing the tree.
- In the same way (by choosing a suitable option from the context menu or using key shortcuts) chance or decision nodes might be injected directly to the edge. To do so, a given edge must be *selected*. 
- `UNDO` and `REDO` toolbar actions are also recommended in tree edition.
- Diagram layout mode as well as layout parameters (e.g. margins) are saved in tree metadata.
- Note that not only standard colors are available in color palette settings



[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

# 10. Known issues
- Sometimes it is reported that the application has pauses in responsiveness under Internet Explorer; if the situation persists on your machine consider switching to other browser.
- Under some configurations (eg. Windows 7 and Internet Explorer 11) there is a problem with repainting of the tree; in such a case consider toggling options *Settings/Other/Disable animations* and *Settings/Other/Force full redraw of edges*; if the problem is not solved consider switching to other browser.
- Under Linux <kbd>Ctrl-Alt-T</kbd> shortcut may conflict with *open terminal*;
- Currently there are be some problems with application on iOS and OS X, we are working on fixing them

[Back to top](https://github.com/bkamins/SilverDecisions/wiki/Documentation#table-of-contents)

***
The project is developed at [Decision Support and Analysis Division](http://kolegia.sgh.waw.pl/pl/kae/struktura/ie/struktura/zwiad/Strony/default.aspx), [Warsaw School of Economics](http://www.sgh.waw.pl/en/Pages/default.aspx) as a part of [ROUTE-TO-PA Project](http://routetopa.eu/) that has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 645860.
<p align = "center"><img src="http://routetopa.eu/wp-content/uploads/2015/06/LogoRtPA-150.png" height="85"> <img src="http://routetopa.eu/wp-content/uploads/2015/06/120x80xeu-flag.jpg.pagespeed.ic.1Y-bLkcGFb@2x.jpg">  </p>