# Testing
## Pre-release testing
Before every release the following tests should be performed:
* Platforms:
    - Windows: latest Chrome, latest FireFox, latest Edge, latest IE
    - Ubuntu: latest Chrome, latest FireFox
    - OS X: latest Chrome, latest FireFox, latest Safari
    - Android: latest Chrome on tablet and on smartphone
* Functionalities:
    - save/load (check if everything is restored)
    - build tree functionalities
    - export to PNG/SVG/PDF
    - changing layout in left pane and toolbar
    - changing details in left pane and toolbar
    - undo/redo
    - defining and recomputing variables
    - changing optimization rule (single criteria)
    - sensitivity analysis all options and reports (visual and CSV)
    - information button
    - changing settings
    - changing to multiple-criteria, generating league table report, changing parametrization in left pane and changing appropriate settings
    - switching between one and two criteria both ways

## Automated tests and CI
Automated unit test are implemented using [Jasmine.js](https://jasmine.github.io/) and  [Karma Test Runner](https://karma-runner.github.io).

Additionally [Travis-CI](https://travis-ci.org/) is used to automatically build and run unit tests on each module after every push to GitHub repository. It also automatically uploads code coverage reports to [codecov.io](https://codecov.io/)

### Writing unit tests

Unit tests are located in `*.spec.js` files in the `test` directory. Test specifications are implemented using [Jasmine.js](https://jasmine.github.io/). 
An introduction to the Jasmine.js test framework can be found [here](https://jasmine.github.io/edge/introduction)

Tests can be run using following gulp commands:
* `gulp test` - run tests in the single run mode
* `gulp test-watch` - run tests in the continuous mode, watching for changes and reruning tests automatically. 

Tests for the main application module use prebuilt distribution files of the SilverDecision app, and are written in the Javascript ES5.

Tests for all the submodules import code from source and are written in the Javascript ES6. If you aren’t familiar with ES6 yet, Babel has a great rundown of its features [here](https://babeljs.io/learn-es2015/).

#### Controlling which tests to run
If you want to exclude a specific test, simply use `xit()`  instead of `it()`. 
If you want to exclude an entire describe block, use `xdescribe()` instead of `describe()`.
The x means exclude, you can find more about this topic [here](https://jasmine.github.io/edge/introduction#section-Disabling_Suites).

If you want to run a specific test or suite, use `fit()` or `fdescribe()`. The f stands for focus.

#### Simple example
Lets write a simple test for the `ComputationsManager` in the `sd-computations` module.

First you need to create a new specification file in the `test/specs` directory, e.g. `simple-test.spec.js` . 

Next you need to import some code, in this case `ComputationsManager` from source and `DataModel` and `domain` from `sd-model` module:

```javascript
import {ComputationsManager} from '../../src/computations-manager'
import {DataModel, domain} from "sd-model";
```

Then you can define test suite using describe block, e.g:
```javascript

describe("ComputationsManager",  function() {
  let dataModel;
  let computationsManager;
  let ruleName = "expected-value-maximization";

  //beforeEach function is called once before each spec in the describe in which it is called
  beforeEach(function () {
        dataModel = new DataModel(); 
        computationsManager = new ComputationsManager({ruleName: ruleName}, dataModel); 

        dataModel.code = 'a = 1 \nb=2'; //set global expression code

        //Create root node
        let root = new domain.DecisionNode();
        root.code = 'c = a + b + 1'; //set some expression code for node
        dataModel.addNode(root);

        //Next lets add some child nodes
        let node2 = new domain.ChanceNode();
        let edge = dataModel.addNode(node2, root);
        edge.setPayoff('c');  // equivalent to edge.setPayoff('c', 0) - 0 - index

        let node3 = new domain.TerminalNode();
        edge = dataModel.addNode(node3, node2);
        edge.setPayoff(1); 
  });

  // Calls to beforeAll, afterAll, beforeEach, afterEach, and it can take an optional single argument 
  // that should be called when the async work is complete.
  it("should recompute tree correctly", function(done)  {

        // recompute function is async and returns ES6 Promise
        computationsManager.recompute(false, true).then(() => { 

            //We expect the defined tree to be valid
            expect(computationsManager.isValid()).toBeTruthy();

            let root = dataModel.getRoots()[0]
            let payoff = root.computedValue(ruleName, 'payoff[0]');

            //We expect payoff to be equal 5
            expect(payoff.valueOf()).toEqual(5);
  
            // The done callback function call indicates that the 'it' spec has completed.
            done();
        }).catch(e=>{
            // The done.fail function fails the spec and indicates that it has completed.
            done.fail(e);
        });
    });

}
```





# Architecture

SilverDecisions is a browser-based application. It can be used as a standalone webapp or it can be easily included in any HTML web page. 

The project is built with JavaScript ECMAScript 6 compiled to ES5 with [Babel](https://babeljs.io/), [npm](https://nodejs.org) and [gulp](https://gulpjs.com).

## Dependencies 
SilverDecisions was created without any heavy javascript and css frameworks (e.g Angular, Bootstrap) to ensure maximum portability and ease of use in existing web applications. 

Core dependencies are:
* [D3.js](https://d3js.org/) v4
* [Math.js](http://mathjs.org/)
* [i18next](http://i18next.com/)
* [lodash](https://lodash.com/)

All javascript dependencies are imported as ES6 modules and are prepackaged in the distribution files. List of all prepackaged dependencies may be found in `package.json` file.

Icons used in the app come from [Material Icons](https://material.io/icons/) and are [included via Google Web Fonts](http://google.github.io/material-design-icons/#setup-method-1-using-via-google-web-fonts).

## Project structure

The project is divided into [the main application module](https://github.com/SilverDecisions/SilverDecisions) and 6 separate submodules:

* [sd-tree-designer](https://github.com/SilverDecisions/sd-tree-designer) - decision tree designer module, responsible for tree visualisation and construction
* [sd-computations](https://github.com/SilverDecisions/sd-computations) - module responsible for all more complex computations (e.g. objective rules, sensitivity analysis)
* [sd-model](https://github.com/SilverDecisions/sd-model) - data model representation and simple operations on the decision tree model 
* [sd-expression-engine](https://github.com/SilverDecisions/sd-expression-engine) - expression engine implementation (based mainly on Math.js)
* [sd-utils](https://github.com/SilverDecisions/sd-utils) - shared utils module
* [sd-random](https://github.com/SilverDecisions/sd-random) - tools for generating random numbers from various distributions

### Main application project structure

* `demo` - demo usage of SilverDecisions
* `dist` - distribution folder generated with gulp 
* `docs` - website of SilverDecisions
* `src` - source files directory
* `test` - unit tests
* `test\trees` - full JSON trees used for regression testing. Filename format should be `[test name]_[pass|fail|fail_hard].json`, where `pass` means that the tree should produce no errors when loaded and `fail` means that there is some error in the tree that should be detected by SilverDecisions. A special case of fail is `fail_hard` which indicated a file that is malformed (was not properly generated using SilverDecisions).

#### Source files directory structure

 * `dialogs` - dialog popups 
 * `form` - html form utils 
 * `jobs` - files responsible for sensitivity analysis jobs handling and plotting
 * `league-table` - files related with MCDM league table
 * `i18n` - internationalization files (i18n is implemented using [i18next](http://i18next.com/)); there is a tool `check_trans.py` in this directory that checks if all internationalization files are valid and consistent
 * `styles` - [Sass scss](http://sass-lang.com) styles source directory, compiled to css with [gulp-sass](https://github.com/dlmanning/gulp-sass) plugin 
 * `templates` - HTML template partials, compiled with [lodash template function](https://lodash.com/docs/4.17.2#template)
 * `validation` - validators
 
#### Main GIT repository branches:
* `master` - contains current stable production version
* `dev` - contains development version.

# Quick start

1. Clone the repository
2. Make sure `nodejs` and 'npm' is installed in your system (nodejs.org). 
3. Install `gulp-cli` (gulpjs.com) and `bower` (bower.io) globally:  `npm install --global gulp-cli bower` 
4. Run `npm install` to install project's required modules

> Build project with `gulp` 

> Watch changes and rebuild project automatically with `gulp watch`

# Gulp tasks

* `default` - build project
* `watch` -  watch changes and rebuild project automatically
* `build-js` - build and minify js
* `build-css` - build and minify css
* `docs-gen` - update silver-decision files in docs
* `test` - run [jasmine](https://jasmine.github.io/) unit tests with [karma test runner](https://karma-runner.github.io)

You can run `default`, `watch`, `build-js`, `build-css` tasks with `--dev` argument to skip files minification, e.g.:

`gulp watch --dev`

# Sample usage

SilverDecisions application is created with a **SilverDecisions.App** constructor function:
```javascript

var container = "#app-container";
var config = { //optional config object
    ...
};
var data = { ... }; // optional object/json string with saved diagram

var app = new SilverDecisions.App(container, config, data);  

```
# Configuration

The **SilverDecisions.App** function takes 3 parameters:

1. id, selector or DOM element of app container element
2. optional config object
3. optional object/json string with saved diagram 

Configuration object properties:

* **readOnly** - boolean (default: false)
* **logLevel** - logging level (default: 'warn')
* **workerUrl** - computations web worker URL
* **jobRepositoryType** - job repository type (default: 'idb' - IndexedDB)
* **clearRepository** - clear job repository on initialization, boolean (default: false)
* **lng** - GUI language key ('en')
* **buttons** - an object with the toolbar buttons visibility configuration:
    * **new** - new diagram button (true)
    * **save** - save current diagram button (true)
    * **open** - open existing diagram button (true)
    * **exportToPng** - export to PNG button (true)
    * **exportToSvg** - export to SVG button (true)
* **exports** - an object with the diagram export options:
    * **show** - show 'export' toolbar group (true)
    * **serverUrl** - url of the export server ('http://export.highcharts.com')
    * **pdf** - PDF export configuration object:
        * **mode** - export mode, available values: 'client', 'server', 'fallback' ('server')
    * **png** - PNG export configuration object:
        * **mode** - export mode, available values: 'client', 'server', 'fallback' ('fallback')
* **rule** - default objective rule name ('expected-value-maximization')
* **format** - an object with default [number format options](https://developer.mozilla.org/pl/docs/Web/JavaScript/Reference/Global_Objects/NumberFormat):
    * **payoff1** - payoff 1 number format options:
        * **style** - ('currency')
        * **currency** - ('USD')
        * **currencyDisplay** - ('symbol')
        * **minimumFractionDigits** - (0)
        * **maximumFractionDigits** - (2)
        * **useGrouping** - (true)
    * **payoff2** - payoff 2 number format options:
        * **style** - ('decimal')
        * **currency** - ('USD')
        * **currencyDisplay** - ('symbol')
        * **minimumFractionDigits** - (0)
        * **maximumFractionDigits** - (2)
        * **useGrouping** - (true)
    * **probability** - probability number format options:
        * **style** - ('decimal')
        * **minimumFractionDigits** - (2)
        * **maximumFractionDigits** - (3)
        * **useGrouping** - (true)
* **jsonFileDownload** - enable/disable json file download after the 'save' button is clicked (true)
* **title** - default diagram title ('')
* **description** - default diagram description ('')
* **leagueTable** - default league table options:
    * **plot** - plot options:
        * **maxWidth** - max width ('800px')
        * **groups** - legend groups config:
            * **highlighted** - highlighted group
                * **color** - color ('#008000')
            * **highlighted-default** - highlighted-default group
                * **color** - color ('#00bd00')
            * **extended-dominated** - extended-dominated group
                * **color** - color ('#ffa500')
            * **dominated** - dominated group
                * **color** - color ('#ff0000')
            * **default** - default group
                * **color** - color ('#000000')
* **treeDesigner** - an object with the default tree designer options, described below


## treeDesigner configuration object properties
* **margin** - an object containing default plotting canvas margins
    * **left** - (25)
    * **right** - (25)
    * **top** - (25)
    * **bottom** - (25)
* **layout** - default layout settings
    * **type** - available values: 'manual', 'tree', 'cluster' ('tree')
    * **nodeSize** - node symbol size (40)
    * **gridHeight** - grid height   (75)
    * **gridWidth** - grid width (150)
    * **edgeSlantWidthMax** - maximum slant for plotting the sloping part of the edge (20)    
* **fontFamily** - ('sans-serif')
* **fontSize** - ('12px')
* **fontWeight** - ('normal')
* **fontStyle** - ('normal')
* **node** - [node settings](https://github.com/SilverDecisions/SilverDecisions/wiki/4.-Application-settings#user-content-node) 
    * **strokeWidth** - stroke width ('1px')
    * **optimal** - settings for nodes that belong to an optimal path
        * **stroke** - stroke color ('#006f00')
        * **strokeWidth** - stroke width ('1.5px')
    * **label**
        * **fontSize** - label font size ('1em')
        * **color** -  label font color ('black')
    * **payoff** - settings for payoffs in nodes
        * **fontSize** - font size ('1em')
        * **color** - font color ('black')   
        * **negativeColor** - font color for negative payoffs ('#b60000')   
    * **decision** - settings for decision nodes
        * **fill** - fill color ('#ff7777')
        * **stroke** - stroke color ('#660000')
        * **selected** - settings for selected decision nodes
            * **fill** - fill color ('#aa3333')
    * **chance** - settings for chance nodes
        * **fill** - fill color ('#ffff44')
        * **stroke** - stroke color ('#666600')
        * **selected**  - settings for selected chance nodes
            * **fill** - fill color ('#aaaa00') 
    * **terminal** - settings for terminal nodes
        * **fill** - fill color ('#44ff44')
        * **stroke** - stroke color ('black')
        * **selected**  - settings for selected terminal nodes
            * **fill** - fill color ('#00aa00')
        * **payoff**  settings for terminal nodes' payoffs
            * **fontSize** - font size ('1em')
            * **color** - font color ('black')
            * **negativeColor** - font color for negative payoffs ('#b60000')
* **edge** - [edge settings](https://github.com/SilverDecisions/SilverDecisions/wiki/4.-Application-settings#user-content-edge) 
    * **stroke** - stroke color for the edges ('#424242')
    * **strokeWidth** - stroke width ('1.5')
    * **optimal** - settings for optimal edges
        * **stroke** - ('#006f00')
        * **strokeWidth** - ('2.4')
    * **selected** - settings for selected edges
        * **stroke** - stroke color ('#045ad1')
        * **strokeWidth** - stroke width ('3.5')
    * **label**
        * **fontSize** - label font size ('1em')
        * **color** - label font color ('black')
    * **payoff** - settings for edges' payoffs
        * **fontSize** - font size ('1em')
        * **color** - font color ('black')   
        * **negativeColor** - font color for negative edges' payoffs ('#b60000')   
* **probability** - probability font options
    * **fontSize** - font size ('1em')
    * **color** - font color ('#0000d7')
* **title** - diagram title settings
    * **fontSize** - font size ('16px')
    * **fontWeight** - font weight ('bold')
    * **fontStyle** - font style ('normal')
    * **color** - font color ('#000000')
    * **margin** 
        * **top** - title top margin (15)
        * **bottom** - title bottom margin (10)
* **description** - diagram subtitle settings
    * **show** - show description on diagram as subtitle (true)
    * **fontSize** - subtitle font size ('12px')
    * **fontWeight** - subtitle font weight ('bold')
    * **fontStyle** - subtitle font style ('normal')
    * **color** - subtitle font color ('#000000')
    * **margin** 
        * **top** - subtitle top margin (5)
        * **bottom** - subtitle bottom margin (10)
* **disableAnimations** - disable all diagram animations (false)
* **forceFullEdgeRedraw** - force full redraw of edges (false)
* **hideLabels** - do not show labels when drawing tree (false)
* **hidePayoffs** - do not show payoffs when drawing tree (false)
* **hideProbabilities** - do not show probabilities when drawing tree (false)
* **raw** - show unevaluated payoffs and probabilities (raw code input is shown; default: false)

# Custom javascript events
* `SilverDecisionsSaveEvent` - an event fired after the 'save current diagram button' was clicked by the user. Event object's `detail` property value is set to a JSON string with saved diagram data. Example usage:
```javascript
document.addEventListener('SilverDecisionsSaveEvent', function(evt){
    console.log(evt.detail);
});
```


# JSON file format

SilverDecisions JSON object has following properties:

* **SilverDecisions** - version of the SilverDecisions app used to save diagram file (**required**)
* **buildTimestamp** - build timestamp (unix timestamp)
* **savetime** - diagram save time in ISO 8601 UTC time format
* **lng** - GUI language key
* **viewMode** - view mode (`criterion1`, `criterion2`, `twoCriteria`)
* **rule** - objective rule name
* **title** - diagram title
* **description** - diagram description
* **format** - number format options (same as described in the [Configuration section](#user-content-configuration))
* **treeDesigner** - tree designer options (same as described in the [Configuration section](#treedesigner-configuration-object-properties))
* **data** - saved data model object:
    * **trees** - decision trees data; list of the root nodes (**required**, may be an empty array)
    * **texts** - list of floating texts
    * **expressionScope** - object with global expression scope
    * **code** - global code
    * **payoffNames** - payoff names (MCDM)
    * **defaultCriterion1Weight** - default criterion1 weight (MCDM)
    * **weightLowerBound** - weight lower bound (MCDM)
    * **weightUpperBound** - weight upper Bound (MCDM)
* **sensitivityAnalysis** - saved sensitivity analysis parameters

# Data Model

**Point**
* **x**
* **y**

**Node**
* **type** - 'decision', 'chance' or 'terminal'
* **childEdges** - list of edges going out of the node
* **name** - label of the node
* **location** - point
* **code** - code defined in this node
* **expressionScope** - object with local expression scope
* **computed** - computed values

**Edge**
* **parentNode** - parent node
* **childNode** - child node
* **name** - edge label
* **probability** 
* **payoff** 
* **computed** - computed values

**Text** (floating text)
* **value** - text value
* **location** - point


