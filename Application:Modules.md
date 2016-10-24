## Overview

Modules are the backbone for creating reusable components in 
[Blueprint.js](https://github.com/onehilltech/blueprint). A module encapsulates
reusable business-logic (e.g., view, controllers, routers, and models) that can
be integrated into an existing [Blueprint.js](https://github.com/onehilltech/blueprint)
application.

## Location

Not applicable

## Creating a module

Module have the same application structure as a 
[Blueprint.js](https://github.com/onehilltech/blueprint) application. The 
main difference is a module is [Blueprint.js](https://github.com/onehilltech/blueprint)
application that has been marked as a module.

[Blueprint.js](https://github.com/onehilltech/blueprint) modules have `blueprint-module`
as a keyword `package.json` file.

You can use the [blueprint-cli](https://github.com/onehilltech/blueprint-cli)
to initialize an application as a module:

    blueprint module init

Now, just push the application to its target repo, and publish the application
on [npm](https://www.npmjs.com) for easy access.

## Installing a module

Installing a [Blueprint.js](https://github.com/onehilltech/blueprint) module is as
easy as installing a node module:

    npm install [name-of-module] --save

When the [Blueprint.js](https://github.com/onehilltech/blueprint) application is started,
it will automatically detect all modules from the dependencies in `package.json` and load
them.

## Using artifacts from a module