[**<** Back to **Documentation**](https://github.com/bkamins/SilverDecisions/wiki/Documentation)

Sequentiality and uncertainty are inherent in practical decision making. The former means that decision makers have to consider multi-staged strategies, encompassing several actions following one another, rather than only a single action. The latter, that a decision makers' payoffs depend not only on actions but also on exogenous events (states of the world), which may often be perceived as random. The actions and reactions are usually intertwined, further complicating the picture. Decision trees are used as a model that helps to discover, understand and communicate the structure of such decision problems.

A simple decision tree created with SilverDecisions is presented below (you can run SilverDecisions file containing this tree [here](http://silverdecisions.pl/SilverDecisions.html?LOAD_SD_TREE_JSON=https://raw.githubusercontent.com/wiki/bkamins/SilverDecisions/decisiontree%402016.11.18_23.38.14.json)).

<p align = "center"><img src ="https://github.com/bkamins/SilverDecisions/wiki/decisiontree@2016.11.18_23.51.49.png">
</p>   

# Decision tree model

Decision tree model describes and visualizes a *sequential* decision problems under *uncertainty* in a tree-like diagram. This means that decision trees may be useful in such problems:
- the decision maker takes several actions following one another,
- the states of the world may differ based on the decisions that have already been made,
- some decisions may result in more accurate probability estimates of those states.

The tree-like diagram presents **possible decisions** to be made, **independent events** that may happen, and the **outcomes** associated with combinations of those decisions and events. There are two parameters that must be determined: **the probabilities of events** and **the values**. The former represents the probability that the specified state of world happens. As the possible states of world within one reaction are in fact competing events, the sum of their probabilities must be equal to 1. Then, *the values* stand for payoffs as the consequence of a decision or a state of world. It might be either profit or loss. Decision tree model includes one more concept: **expected value** (or expected utility). It is calculated as the probability-weighted average of the values for competing decision-and-event sets. Expected value indicates how much one may earn or loose by making optimal decisions (this means such decisions that maximize gains and minimize losses). Finally, *outcome associated with decisions and events* represents the total consequence of a set of decisions-and-events in the whole decision process. It might be interpreted as a decision maker's payoff - the result of both his decisions and the independent events that has occurred. 

Decision trees with their easy to interpret structure are excellent tools for decision analysis problems. They enable investigating the possible decision outcomes and they help to choose between certain courses of action. A main goal of decision tree model is to determine the best possible decision, which represents the highest payoff or the slightest loss. 

# Decision tree structure

Decision tree is constructed using a directed graph from left to right with set of nodes that split into three disjoint sets: 
- **decision nodes** - typically represented as squares, 
- **chance nodes** - represented as circles,
- **terminal nodes** - represented as triangles. 

The leftmost node is called **root node** and it is the first decision node (first red square from the left - see *A simple investment decision model* above). In *decision nodes* it is the decision maker who makes the choice, that is selects exactly one of the branches emanating from this decision node. Those **branches** represent the set of available decision alternatives (actions). In a *chance node* (yellow circles - a sample tree above) each of the edges stemming from it - a reaction - is selected randomly with a given probability of event. *Terminal nodes* (blue triangles on a sample tree above) represent the outcome of a sequence of actions/reactions from root node to that particular terminal node. Terminal node is the endpoint: no decisions can be made an no events may occur afterwards.

In SilverDecisions application the probabilities of events and the values associated with those events or decisions are defined in edges. Expected values calculated for every set of decisions-and-events are displayed in each decision/chance node, while terminal nodes show the outcomes and the probabilities that one end up in a specified terminal node. 

Note, that each edge is combined with two nodes: the one on the left, from which the edge comes out is called **parent node** and the second one on the right is called **child node**. **Subtree** is an another term associated with decision trees - it represents that part of the tree which starts in any child node and all together with its descendants form a subtree. For instance, the subtree staring in the root node is the entire tree.

[**>** Move on to **Create your first decision tree with SilverDecisions**](https://github.com/bkamins/SilverDecisions/wiki/Create-your-first-decision-tree-with-SilverDecisions)

***
The project is developed at [Decision Support and Analysis Division](http://kolegia.sgh.waw.pl/pl/kae/struktura/ie/struktura/zwiad/Strony/default.aspx), [Warsaw School of Economics](http://www.sgh.waw.pl/en/Pages/default.aspx) as a part of [ROUTE-TO-PA Project](http://routetopa.eu/) that has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 645860.
<p align = "center"><img src="http://routetopa.eu/wp-content/uploads/2015/06/LogoRtPA-150.png" height="85"> <img src="http://routetopa.eu/wp-content/uploads/2015/06/120x80xeu-flag.jpg.pagespeed.ic.1Y-bLkcGFb@2x.jpg">  </p>
