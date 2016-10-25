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

## Configuring a module

Module are best configured via a corresponding configuration file located
in `apps/config`. Refer to the documentation for the module of interest 
to learn its support configuration values.

## Using artifacts from a module

The artifacts from a module are merged with those from the application 
and are available via:

```javascript
app.<artifact>
```

For example, to access the models from a module named `example-module`, you can
access it directly via:

```javascript
app.models

```
 
This implies that artifacts of the same name will overwrite each other. To access 
an artifact from a specific module, use:

```javascript
app.modules[<module-name>].<artifact>
```

For example, the model from the previous example can be access via:

```javascript
app.modules['example-module'].models
```

### Routers

### Listeners

Listeners in a module are automatically loaded by the application, and
respond to events of interest. This makes it possible for the application
to communicate with a module, or the module to react when other modules
emit events of interest.

### Configurations

Configuration files in a module are not loaded by the application. Moreover,
they are not to be installed by npm, as `app/configs` should always be listed
in `.npmignore`.