[**<** Back to **Create your first decision tree with SilverDecisions**](https://github.com/bkamins/SilverDecisions/wiki/Create-your-first-decision-tree-with-SilverDecisions)

# Mouse and keyboard actions

## Mouse actions:
- **left mouse button**: node and edges selection (you can select multiple objects by left-clicking on the canvas and moving the mouse)
- **right mouse button**: context menu (adding/manipulating nodes, copy-paste, adding text box)
- **left mouse double click**:  context menu (adding/manipulating nodes, copy-paste, adding text box)

## Keyboard shortcuts
- **Del**: delete selected nodes
- **Ctrl-C/X**: copy/cut selected nodes
- **Ctrl-V**: paste copied nodes as a subtree of a selected node
- **Ctrl-Y/Z**: undo/redo
- **Ctrl-Alt-D/C/T**: add new Decision/Chance/Terminal subnode of a selected node

# Actions in left panel

## Layout
- **Horizontal margin**: set margin from the left of the canvas of the diagram
- **Vertical margin**: set margin from the top of the canvas of the diagram
- **Node size**: set the scaling of the nodes
- **Edge slant (max)**: set the maximum slant for plotting the sloping part of the edge
- **Width**: horizontal separation of nodes of the tree (is shown only for `TREE` or `CLUSTER` layout mode)
- **Height**: vertical separation of nodes of the tree (is shown only for `TREE` or `CLUSTER` layout mode)

## Details
- **Title**: type the title for the diagram
- **Description**: type the description for the diagram - it is displayed right under the title in a smaller font size (can span multiple lines by pressing <kbd>enter</kbd>)

## Decision/Chance/Terminal Node
Is shown only if node is selected
   
### Decision Node
- **Label**: type the *decision name*  (can span multiple lines by pressing <kbd>enter</kbd>)
- **Connections**: Labels and payoffs of specified edges *(is shown only if some edges emanate from the decision node)*

### Chance Node
- **Label**: type the *event name*  (can span multiple lines by pressing <kbd>enter</kbd>)
- **Connections**: Labels, payoffs and probabilities of specified edges *(is shown only if some edges emanate from the chance node)*

### Terminal Node
- **Label**: type the *endpoint name* (can span multiple lines by pressing <kbd>enter</kbd>)

## Edge
Is shown only if edge is selected
- **Label**: type *action name* or *reaction name*  (can span multiple lines by pressing <kbd>enter</kbd>)
- **Payoff**: type the value of specified action/reaction
- **Probability**: type the probability of specified reaction *(is shown only for chance nodes)*

## Floating text
Is shown only if floating text is selected. 
- **Text**: any text can be entered to this dialog. Note, that text can span multiple lines by pressing <kbd>enter</kbd>


# Toolbar actions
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

#  Linking to your decision tree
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


[**>** Move on to **Application settings**](https://github.com/bkamins/SilverDecisions/wiki/Application-settings)

***
The project is developed at [Decision Support and Analysis Division](http://kolegia.sgh.waw.pl/pl/kae/struktura/ie/struktura/zwiad/Strony/default.aspx), [Warsaw School of Economics](http://www.sgh.waw.pl/en/Pages/default.aspx) as a part of [ROUTE-TO-PA Project](http://routetopa.eu/) that has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 645860.
<p align = "center"><img src="http://routetopa.eu/wp-content/uploads/2015/06/LogoRtPA-150.png" height="85"> <img src="http://routetopa.eu/wp-content/uploads/2015/06/120x80xeu-flag.jpg.pagespeed.ic.1Y-bLkcGFb@2x.jpg">  </p>
