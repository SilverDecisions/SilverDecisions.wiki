SilverDecisions is a browser-based application. It can be used as a standalone webapp or it can be easily included in any HTML web page. 

The project is built with JavaScript ECMAScript 6 compiled to ES5 with [Babel](https://babeljs.io/), [npm](https://nodejs.org) and [gulp](https://gulpjs.com).

Core dependencies are:
* [D3.js](https://d3js.org/) v4
* [Math.js](http://mathjs.org/)
* [i18next](http://i18next.com/)
* [lodash](https://lodash.com/)

All javascript dependencies are imported as ES6 modules and are prepackaged in the distribution files. List of all prepackaged dependencies may be found in `package.json` file.

Icons used in the app come from [Material Icons](https://material.io/icons/) and are [included via Google Web Fonts](http://google.github.io/material-design-icons/#setup-method-1-using-via-google-web-fonts).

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

# Project structure

* `demo` - demo usage of SilverDecisions
* `dist` - distribution folder generated with gulp 
* `docs` - website of SilverDecisions
* `src` - source files directory
* `test` - unit tests

## Source files directory structure
 * `i18n` - internationalization files (i18n is implemented using [i18next](http://i18next.com/)); there is a tool `check_trans.py` in this directory that checks if all internationalization files are valid and consistent
 * `model` - data model implementation classes
 * `objective` - objective rules 
 * `styles` - [Sass scss](http://sass-lang.com) styles source directory, compiled to css with [gulp-sass](https://github.com/dlmanning/gulp-sass) plugin 
 * `templates` - HTML template partials, compiled with [lodash template function](https://lodash.com/docs/4.17.2#template)
 * `tree-designer` - decision tree designer files
 * `validation` - validators
 
# Sample usage

SilverDecisions application is created with a **SilverDecisions** constructor function:
```javascript

var container = "#app-container";
var config = { //optional config object
    ...
};
var data = { ... }; // optional object/json string with saved diagram

var app = new SilverDecisions(container, config, data);  

```
# Configuration

The **SilverDecisions** function takes 3 parameters:

1. id, selector or DOM element of app container element
2. optional config object
3. optional object/json string with saved diagram 

Configuration object properties:

* **readOnly** - boolean (default: false)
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
    * **payoff** - payoff number format options:
        * **style** - ('currency')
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
* **treeDesigner** - an object with the default tree designer options

# Custom javascript events
* `SilverDecisionsSaveEvent` - an event fired after the 'save current diagram button' was clicked by the user. Event's `details` property value is set to a JSON string with saved diagram data. Example usage:
```javascript
document.addEventListener('SilverDecisionsSaveEvent', function(evt){
    console.log(evt.detail);
});
```

# JSON file format

//TODO

SilverDecisions developer's guide is under construction.