## Overview

Resources are data objects on the server that typically support CRUD
operations from database theory.

## Location

Resources have no physical location in a 
[Blueprint.js](https://github.com/onehilltech/blueprint) application. Instead,
a resource is composed of a controller, model, and router.

## Defining a Resource

We are going to assume you have a model already defined.

### Defining the Resource Controller

Resource controllers are a specialized implementation of a controller that 
are expected to implement the following methods:

| Method  | HTTP Verb   | Description              | URL        |
|---------|-------------|--------------------------|------------|
| create  | POST        | Create a resource        | /          |
| get     | GET         | Get a single resource    | /:id       |
| getAll  | GET         | Query a set of resources | /          |
| update  | PUT         | Update a resource        | /:id       |
| delete  | DELETE      | Delete a resource        | /:id       |

The resource controller is also expected to define the property `resourceId`,
which corresponds to the `:id` parameter used by the resource router when
mapping the individual routes to the controller. Here is an example
resource controller for messages:

```javascript
// app/controllers/MessageResourceController.js

'use strict';

var blueprint = require ('@onehilltech/blueprint')

function MessageResourceController () {
  blueprint.Controller.call (this);
}

blueprint.controller (MessageController);

module.exports = MessageController;

MessageController.prototype.__defineGetter__ ('resourceId', function () {
  return 'messageId';
});

MessageController.prototype.create = function () {
  // create a new resource
}

MessageController.prototype.get = function () {
  // get a single resource
}

MessageController.prototype.getAll = function () {
  // query a list of resources
}

MessageController.prototype.update = function () {
  // update a single resource
}

MessageController.prototype.delete = function () {
  // delete a single resource
}

```

Each controller method will correspond to a HTTP verb exposed by
a [resource controller](#defining-the-resource-router). Each method on
the controller is expected to either create a model, retrieve one or
more models, update an existing model, or delete a model. For methods
that access a single resource (i.e., those with `:id`), then id is 
expected to be available via `req.params`. In the example above, the
id will be available via `req.params.messageId`.

[Blueprint.js](https://github.com/onehilltech/blueprint) does not 
provide a default resource controller implementation because its 
implementation is dependent on the target data model. For example, 
a resource controller for accessing a model store in 
[MongoDB](https://github.com/onehilltech/blueprint-mongodb/blob/master/lib/ResourceController.js)
will be different from a resource controller for access a model 
stored in a SQL database. The resource controller for the target
models, however, will implement the expected interface in the 
table above.

### Defining the Resource Router

The resource router exposes the entry point to a resource via a 
resource controller. You define a resource in the router definition
file.

```javascript
// app/routers/MessageRouter.js

module.exports = {
  '/messages': {
    resource: {
      controller: 'MessageController',

      // optional list of operations to allow
      allow: ['create', 'getOne', 'getAll', 'update', 'delete'], 

      // optional list of operations to disallow
      deny: ['create', 'getOne', 'getAll', 'update', 'delete'],
    }
  }
};
```

The only difference is that instead of binding the methods to actions on
the controller, you just use the `resource` property. The `resource` property
must define a `controller` property, which is the name of the target resource
controller. Lastly, you can optional specify what methods on the resource
controller are supported via blacklisting or whitelisting. Any methods not
support will return 404 status code.

It is also possible to define sub-routes based on the resource controller
routes. Just make sure you include the resource id as a parameter in the 
router. 

```javascript
  '/messages': {
    resource: { controller: 'MessageController' },
    '/:messageId': {
      '/comment': { 
        post: { action: 'MessageController@postComment' }
      }
    },
  }
```

Happy Coding!