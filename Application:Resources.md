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

Each controller method will correspond to a HTTP verb exposed by
a [resource controller](#defining-the-resource-router). Each method on
the controller is expected to either create a model, retrieve one or
more models, update an existing model, or delete a model. For methods
that access a single resource (i.e., those with `:id`), then id is 
expected to be available via `req.params`.

[Blueprint.js](https://github.com/onehilltech/blueprint) does not 
provide a default resource controller implementation. This is because
the implementation of a controller is heavily depending on the data
model. For example, a resource controller for accessing a model 
store in [MongoDB](https://github.com/onehilltech/blueprint-mongodb/blob/master/lib/ResourceController.js)
will be different from a resource controller for access a model 
stored in a SQL database. The resource controller for the target
models, however, will implement the expected interface in the 
table above.

### Defining the Resource Router
