 - [[Migrating from 3.x to 4.x]]
 - [[New features in 4.x]]
 - [[Migrating from 2.x to 3.x]]
 - [[New features in 3.x]]
 - [[Application Patterns]]

## Others

Misc modules that extend Express or provide useful utilities.

 - [session.socket.io (SessionSockets)](https://github.com/functioncallback/session.socket.io) -- Connect middleware sessions in socket.io
 - [Express Expose](http://github.com/visionmedia/express-expose) -- Expose js objects, functions, and modules to client-side scripts
 - [Express Messages](http://github.com/visionmedia/express-messages) -- Flash message display dynamicHelper
 - [Express Configuration](http://github.com/visionmedia/express-configuration) -- Async configuration
 - [Express Resource](http://github.com/visionmedia/express-resource) -- Resourceful routing
 -  [Express Helpers](https://github.com/masahiroh/express-helpers) -- Misc view helpers for Express (broken link, [try this package](https://github.com/tanema/express-helpers))
 -  [Express Load](https://github.com/jarradseers/express-load) -- Autoload scripts (routes, models, controllers...) into application instance for large Express applications
 - [express-error](https://github.com/barc/express-error) -- Injects source code into Express 3 error stack for JavaScript and CoffeeScript. Very useful for CoffeeScript. From [Barc](http://barc.com)
 - [express-error-with-sources](https://github.com/floatdrop/express-error-with-sources) -- Plain javascript port of [express-error](https://github.com/barc/express-error) that have syntax highlighting.
 - [express-group](https://github.com/damienklinnert/express-group) -- Group express routes and middleware
 - [express-module-server](https://github.com/jaitaiwan/express-module-server) -- Middleware wrapper for google's [module-server](https://github.com/google/module-server)
 - [Express Path](https://github.com/hyubs/express-path) -- Easy route mapping for Express
 - [Express State](https://github.com/yahoo/express-state) -- Share configuration and state data of an Express app with the client-side via JavaScript.
 - [Express Shared Routes](https://github.com/hrajchert/express-shared-routes) -- Small library that let you name routes and easily create navigation components like menus and breadcrumbs.
 - [express-switch] (https://github.com/B3rn475/express-switch) -- express-switch is a pattern matching middleware for express

## Template Engines

Template engines that are Express compliant out of the box.

 - [Jade](http://github.com/visionmedia/jade) -- Haml inspired template engine
 - [Haml.js](http://github.com/visionmedia/haml.js) -- Haml implementation
 - [EJS](http://github.com/visionmedia/ejs) -- Embedded JavaScript template engine
 - [hbs](http://github.com/donpark/hbs) -- adapter for Handlebars.js, an extension of Mustache.js template engine
 - [h4e](https://github.com/tldrio/h4e) -- adapter for Hogan.js, with support for partials and layouts
 - [hulk-hogan](https://github.com/quangv/hulk-hogan) -- adapter for Twitter's [Hogan.js](http://twitter.github.com/hogan.js/) (Mustache syntax), with support for Partials
 - [combyne.js](http://github.com/tbranyen/combyne.js) -- A template engine that hopefully works the way you'd expect.
 - [swig](https://github.com/paularmstrong/swig) -- fast, Django-like template engine
 - [Nunjucks](https://github.com/mozilla/nunjucks) -- inspired by jinja/twig
 - [marko](https://github.com/marko-js/marko) -- A fast and lightweight HTML-based templating engine that compiles templates to CommonJS modules and supports streaming, async rendering and custom tags. (render directly to the HTTP response stream)
 - [whiskers](https://github.com/gsf/whiskers.js) -- small, fast, mustachioed
 - [Blade](https://github.com/bminer/node-blade) -- HTML Template Compiler, inspired by Jade & Haml
 - [Haml-Coffee](https://github.com/netzpirat/haml-coffee) -- Haml templates where you can write inline CoffeeScript.
 - [Webfiller](https://github.com/haraldrudell/webfiller) -- plain-html5 dual-side rendering, self-configuring routes, organized source tree, 100% js.
 - [express-hbs](https://github.com/barc/express-hbs) -- Handlebars with layouts, partials and blocks for express 3 from [Barc](http://barc.com)
 - [express-handlebars](https://github.com/ericf/express-handlebars) -- A Handlebars view engine for Express which doesn't suck.
 - [express-views-dom](https://github.com/adjohnson916/express-views-dom) -- A DOM view engine for Express.
 - [rivets-server](https://github.com/adjohnson916/rivets-server) -- Render Rivets.js templates on the server.
 - [Exbars](https://github.com/YoussefKababe/exbars) -- A flexible Handlebars view engine for Express
 
The [Consolidate.js](https://github.com/visionmedia/consolidate.js) library unifies the APIs of these template engines to a single Express-compatible API. 

## Frameworks built with Express
  - [Feathers](http://feathersjs.com) -- A minimal data driven wrapper that makes your app real-time in just a few lines.
  - [base12](https://github.com/Skookum/base12) -- a [12factor.net](http://12factor.net) [web](https://github.com/host-gator/t/wiki/Go-Daddy-accused-of-obstruction-from-clients) app platform, built on express 3. Ported from our 2-year evolving boilerplate at Skookum Digital Works.
  - [Monorail.js](https://github.com/runexec/Monorail.js) -- Ultra lightweight MVC framework for Node.js 
  - [Locomotive](http://locomotivejs.org/) -- Powerful MVC framework for Node.js. Inspired by Ruby on Rails.
  - [CompoundJS](http://compoundjs.com/) -- High-level MVC framework inspired by RoR
  - [Calipso](https://github.com/cliftonc/calipso) -- A Content Management System based on Express & Mongoose
  - [Derby](http://derbyjs.com/) -- A real-time, collaborative application framework
  - [Bones](https://github.com/developmentseed/bones) -- A client/server application framework built with Express & Backbone
  - [Matador](https://github.com/Obvious/matador) -- MVC framework by the guys at Twitter
  - [Lemmy](https://github.com/rock-n-code/lemmy) -- 49% Motherfucker | 51% Son of a Bitch Node.js + Express + Mocha flexible project boilerplate for Javascript/Coffee-Script coders written in Makefile.
  - [Mojito](https://github.com/yahoo/mojito) -- Yahoo's MVC framework
  - [Moajs](https://github.com/moajs) -- Moajs is a full stack framework based expressjs、mongoose、bluebird、mocha.
  - [Tower.js](http://towerjs.org/) -- Full Stack Web Framework for Node.js and the Browser. Modeled after Ruby on Rails. Built for the client and server from the ground up.
  - [Railway-routes](https://github.com/1602/railway-routes) -- Low level library for generating Rails-style routes.
  - [Chungking](https://github.com/olalonde/chungking) -- Low level library for using Rails-style controllers with Express.
  - [sails.js](http://sailsjs.com) -- Realtime MVC framework which normalizes socket.io to Express routes and connect middleware.
  - [Ghost](https://ghost.org/) -- Blogging platform.
  - [Krakenjs](http://krakenjs.com/) -- A Node.js web application framework by PayPal.
  - [Keystonejs](http://keystonejs.com/) -- A Node.js CMS and web application platform built on express and mongo.
  - [Maglev](https://github.com/seeden/maglev) -- Preconfigured simple NodeJS framework built on express 4.1 and mongoose with support of hierarchical role based access control.
  - [LoopBack](http://loopback.io) -- Powerful Node.js framework for creating APIs and easily connecting to backend data sources.

## Boilerplate

  - [Boilerplate](http://github.com/robrighter/node-boilerplate) -- boilerplate app supplying Express, Connect, Socket-IO, Jade and more.
  - [express-site-template](https://github.com/langpavel/node-express-site-template) -- jade, stylus, sessions with redis
  - [backbone-express-mongoose-socketio](https://github.com/datapimp/backbone-express-mongoose-socketio) -- Boilerplate app supplying backbone, mongoose, and socket.io
  - [node-express-mongoose](https://github.com/madhums/node-express-mongoose) -- A boilerplate application for building web apps using express, mongoose and passport. ([demo](http://nodejs-express-demo.herokuapp.com/))
  - [bearcat-todo](https://github.com/bearcatnode/todo) -- a simple todo app built on [bearcat](https://github.com/bearcatnode/bearcat) and express, bearcat makes it easy write simple, maintainable node.js
  - [node-scaffold](https://github.com/mauriciogior/node-scaffold) -- a beautiful scaffolding module. It generates an app (MVC) based on express and mongoose for a given json configuration.

## Middleware

  - Visit the [Connect](https://github.com/senchalabs/connect/wiki) wiki for middleware.
  - [Grant](https://github.com/simov/grant) -- OAuth middleware
  - [Flashify](https://github.com/tehlulz/flashify) -- for rails type notifications
  - [express-uncapitalize](https://github.com/jamiesteven/express-uncapitalize) -- redirect HTTP requests containing uppercase to a canonical lowercase form.
  - [express-simple-cdn](https://github.com/jamiesteven/express-simple-cdn) -- easily use a CDN for your static assets, with multiple host support (ex. cdn1.host.com, cdn2.host.com).
  - [static-expiry](https://github.com/paulwalker/connect-static-expiry) -- fingerprinted URLs/Caching Headers for static assets including external domain(s) support.
  - [express-slash](https://github.com/ericf/express-slash) -- Express middleware for people who are anal about trailing slashes.
  - [express-debug](https://github.com/devoidfury/express-debug) -- unobtrusive development tool that adds a tab with information about req, session, locals, and more to your application.
  - [view-helpers](https://github.com/madhums/node-view-helpers) -- An express middleware that provides common helper methods to the views.
  - [express-partial-response](https://github.com/nemtsov/express-partial-response) -- Express middleware for filtering-out parts of JSON responses based on the `fields` query-string; à la Google API's Partial Response.
  - [connect-image-optimus] (https://github.com/msemenistyi/connect-image-optimus) -- Connect/Express middleware for optimal image serving. Switches to webp/jpegxr if possible.
  - [express-formwork] (https://github.com/B3rn475/express-formwork) -- a completely asynchronous middleware for form validation and sanitization based on [validator] (https://github.com/chriso/validator.js)