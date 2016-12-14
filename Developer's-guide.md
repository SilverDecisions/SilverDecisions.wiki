SilverDecisions project is built with JavaScript ECMAScript 6 compiled to ES5 with [Babel](https://babeljs.io/), [npm](https://nodejs.org) and [gulp](https://gulpjs.com).

Core dependencies are:
* [D3.js](https://d3js.org/) v4
* [Math.js](http://mathjs.org/)
* [i18next](http://i18next.com/)
* [lodash](https://lodash.com/)

All dependencies are imported as ES6 modules and are prepackaged in the distribution files.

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

* `docs` - website of SilverDecisions
* `demo` - demo usage of SilverDecisions
* `dist` - distribution folder generated with gulp 
* `src` - source files directory
* `test` - unit tests

## Source files directory structure
 * `i18n` - internationalization files (i18n is implemented using [i18next](http://i18next.com/))
 * `model` - data model implementation classes
 * `objective` - objective rules 
 * `styles` - scss styles source directory (sass-lang.com) 
 * `templates` - HTML template partials
 * `tree-designer` - decision tree designer files
 * `validation` - validators
 
# Configuration

//TODO

# JSON file format

//TODO

SilverDecisions developer's guide is under construction.