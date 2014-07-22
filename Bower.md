### Bower

**Web sites are made of lots of things — frameworks, libraries, assets, utilities, and rainbows. Bower manages all these things for you.**

Bower offers a generic, unopinionated solution to the problem of front-end package management, while exposing the package dependency model via an API that can be consumed by a more opinionated build stack. There are no system wide dependencies, no dependencies are shared between different apps, and the dependency tree is flat.

Bower runs over Git, and is package-agnostic. A packaged component can be made up of any type of asset, and use any type of transport (e.g., AMD, CommonJS, etc.).

View complete docs at [Bower](http://bower.io/)


## Installation

```bash
$ npm install -g bower
```
Bower depends on [node](http://nodejs.org/) and [npm](https://www.npmjs.org/). Also make sure that 
[git](http://git-scm.com/) is installed as some bower packages require it to be fetched and installed.

## Quick Start

  See complete command line reference at [ref](http://bower.io/docs/api/)
### Installing packages and dependencies
```bash
# install dependencies listed in bower.json
$ bower install

# install a package and add it to bower.json
$ bower install <package> --save

# install specific version of a package and add it to bower.json
$ bower install <package>#<version> --save
```
### Search packages

[Search Bower packages](http://bower.io/search) and find the registered package names for your favorite projects.

### Use packages

How you use packages is up to you. Use Bower together with [Grunt, RequireJS, Yeoman, and lots of other tools ](http://bower.io/docs/tools/) or build your own workflow with the [API](http://bower.io/docs/api/).

## Features

  We discourage using bower components statically for performance and security reasons (if component has an upload.php file that is not ignored, that can be easily exploited to do malicious stuff).

The best approach is to process components installed by bower with build tool (like [Grunt](http://gruntjs.com/) or [gulp](http://gulpjs.com/)), and serve them concatenated or using module loader (like [RequireJS](http://requirejs.org/)).

## Analytics

Bower can collect anonymous usage statistics. This allows the community to improve Bower and publicly display insights into CLI usage and packages at [stats.bower.io](http://stats.bower.io/).

Data is tracked using Google Analytics and instrumented via [Insight](https://github.com/yeoman/insight). It is made available to all bower team members. Tracking is opt-in upon initial usage. If you'd prefer to disable analytics altogether, you can manually opt-out, or create either a local, or global .bowerrc file with:
```bash
{
  "analytics": false
}
```
## More Information and support

  * [Bower](http://bower.io/docs/about/)
  * [stackOverFlow](http://stackoverflow.com/questions/tagged/bower)
  * [#bower](http://webchat.freenode.net/?channels=bower) on Freenode

### License

  Copyright (c) 2014 Twitter and other contributors

  Licensed under the MIT License