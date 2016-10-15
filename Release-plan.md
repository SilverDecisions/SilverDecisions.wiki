This page is used to maintain requirements for functionalities of SilverDecisions.

# First public release
- [ ] Application must run in major web browsers; tested: Chrome, Firefox, Edge; should work: Safari; it is not guaranteed that all visual elements will work properly on Internet Explorer
- [x] Data model in JSON
- Actions available in GUI
    * change metadata
        - [ ] which objective function should be used for selection of the best path in a tree - payoffs for all algorithms should be internally computed but only one should be shown corresponding to the metadata
        - [x] number precision
        - [x] currency
    * [x] undo/redo
    * [x] auto layout
    * [x] manual layout (moving a node moves also subtree)
    * [x] export the tree representation to vector and raster graphics
    * [x] delete node (along with its subtree)
    * [x] ability to select a subtree and copy it to another part of the tree
    * [x] ability to move a subtree to another part of the tree
    * [x] save/load tree from file to disk
    * [x] add new node (decision, chance or final) as a child of an existing chance or decision node or as a new tree
    * [x] change parameters of a node
    * [x] change parameters of edge
- [ ] recomputation of the tree should be automatic (on-line, this means in particular that error must be signaled in some way when the tree is not feasible)
- [x] maximization of expected value rule
- [ ] maximization of minimum outcome rule
- [ ] maximization of maximum outcome rule
- [x] Every action in GUI changes the data model; the old data model is saved for undo/redo
- [ ] Some way to safeguard against losing work when accidentally browsing is performed (a confirmation message when trying to leave the page)
- [ ] Application checks whether the data and tree structure is valid (e.g. probabilities should sum up to 1.0 and cannot be negative)
- [ ] System must take into account ties (Two different decisions can have the same expected value or other outcome measure); this requires usage of high precision arithmetic
- Data model in JSON has the following minimal information that can be extended in the future without modification of the general structure (structured so that e.g. it is simple to filter out only tree definition data - without graphical data and computation results)
    * model metadata
        - [ ] algorithmic options (which optimization algorithm is used for visualization - initially expected value maximization only (other plausible are maxi-min etc.), possibly state of computations if computations are time consuming)
        - [ ] visualization options (eg. font, number formatting, color skins etc.)
    * tree data; each element (node, edge) has three types of information
        - [x] element definition
        - [x] graphical attributes (like location etc.)
        - [ ] computation results
    * the following information is collected for the types of elements
        - decision node
            * [x] definition: name, list of edges going out (this can be also defined as child nodes - depending on preffered data structure)
            * [x] graphical: location
            * [ ] computation: computed payoff for all available algorithms
        - chance node
            * [x] definition: name, list of edges going out (or child nodes)
            * [x] graphical: location
            * [ ] computation: computed payoff for all available algorithms
        - terminal node
            * [x] definition: name
            * [x] graphical: location
            * [ ] computation: aggregated payoff along path (this is always a sum along the path)
        - edge going out of decision node
            * [x] definition: payoff if this path is taken
            * [x] graphical: none
            * [x] computation: 1/0 if this path is taken in optimal decision under the selected payoff calculation algorithm (this should be reflected graphically)
        - edge going out of chance node
            * [x] definition: name, probability, payoff if this path is taken
            * [x] graphical: none
            * [x] computation: none

# Future releases
- most probable outcome rule; other rules will be specified in the future
- in the future nodes/edges/whole tree will get additional attributes and GUI must support extensibility for setting them
- nice to have is to allow dynamical changing of visual appearance of the tree (skins)
- in the future is is possible that numerical values will be stored as variables set in metadata (eg. in some edge we set a payoff "p", which is a symbol defined in a symbol list in tree metadata); this might be used as an option in GUI to e.g. find "p" that has some property
- in the future apart from the tree payoffs additional visualizations might be done (eg. some plots of sensitivity analysis) or even some automatic transformations of the tree (e.g. inversion of the tree using Bayes rule)
- add support for tablet/mobile
- allow adding "floating text fields" to canvas (e.g. diagram caption)

# Development requirements
- code should be reasonably documented
- ideally some rudimentary developer guide should be provided
- in parallel user documentation should be maintained
