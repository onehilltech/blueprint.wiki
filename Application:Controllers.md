## Overview

Controllers define the business-logic of the application, and connect routes to the models.
 
## Location

All controllers are located in `app/controllers` directory. Controllers must have the suffix 
`Controller.js`.

## Defining a controller

Controllers in [Blueprint.js](https://github.com/onehilltech/blueprint) are JavaScript 
classes exported from a module that must derive from `blueprint.BaseController`. The 
methods on the controller class are candidate for binding to routes. These are called
`binding methods`. The example below shows the initial definition for the `HelloWorldController` 
class.

```javascript
// app/controllers/HelloWorldController.js

var blueprint = require ('@onehilltech/blueprint')
  ;

HelloWorldController () {
  blueprint.BaseController.call (this);
}

HelloWorldController.prototype.getHomePage = function (args) {
  // return handler definition
}

// blueprint.controller () is a helper method for defining a controller. 
// The second parameter is optional if base class is blueprint.BaseController.

blueprint.controller (HelloWorldController /*, blueprint.BaseController*/);

module.exports = HelloWorldController;
```

This controller has one binding method named `getHomePage`. The binding methods
take a single parameter. The parameter has the following properties:

| Name    | Required    | Description          |
|---------|-------------|----------------------|
| path    | Yes         | Path on the router performing the binding   |
| options | No          | [Options defined in the router reaction](https://github.com/onehilltech/blueprint/wiki/Application:Routers#passing-options-to-controller-methods)      |

## Binding Methods on a Controller

Binding methods on a controller are methods designated for binding to 
routes. Using the source code above, let's assume `getHomePage` is a
binding method. There are two methods for implementing binding methods
in [Blueprint.js](https://github.com/onehilltech/blueprint). The elected
approach is defined by the value returned by the binding method.

### Simple Approach

The simple binding method is to return either a Express.js
[middleware function](https://expressjs.com/en/guide/writing-middleware.html), 
or an array of Express.js 
[middleware functions](https://expressjs.com/en/guide/writing-middleware.html). 

```javascript
HelloWorldController.prototype.getHomePage = function (args) {
  return function (req, res) {
    // add implementation here
  };
}
```

### Validate, Sanitize, and Execute (VaSE) Approach

The preferred method is to return an object
that allows you to validate, sanitize, and execute (VaSE) a request. This method
is specific to the [Blueprint.js](https://github.com/onehilltech/blueprint)
framework. It originated from the need to:

1. Validate input data (e.g., query, body, and params),
2. Sanitize the input data by converting it from a string to a type-specific
   variable, such as an Integer, or ObjectId.
3. Execute the request if validation and sanitization passes.

Unfortunately, completing the steps above would either lead to nested
code with multiple return locations, or implementing the same blueprint in 
each binding method. [Blueprint.js](https://github.com/onehilltech/blueprint) 
addresses this problem by allowing binding methods to return an object where 
each concern is separate. [Blueprint.js](https://github.com/onehilltech/blueprint) 
also uses [express-validator](https://github.com/ctavan/express-validator), which 
simplifies the validation and sanitization process.

Here is a binding method to echo the age and name in the input.

```javascript
HelloWorldController.prototype.echoInput = function (args) {
  /**
   * The callback function returns either null to signify no error,
   * or an object (e.g., an Error object or regular object object) to
   * signify an error. 
   *
   * Use blueprint.errors.HttpError to control status code and error 
   * message.
   */
  
  return {
    /**
     * @optional
     *
     * If there is a validation error, then status code 400 is returned to
     * the client.
     *
     * This can also be a express-validator schema definition:
     * validate: { // schema goes here }
     */
    validate: function (req, callback) {
      req.checkBody ('name', 'Missing name parameter').notEmpty ();
      req.checkBody ('age', 'Missing age').notEmpty ().isInt ({min: 0});
      return callback (req.validationErrors (true));
    },

    /**
     * @optional
     *
     * If there is a sanitization error, then status code 400 is returned to
     * the client.
     */
    sanitize: function (req, callback) {
      req.sanitizeBody ('age').toInt ();
      return callback (null);
    },

    /**
     * @required
     */
    execute: function (req, res, callback) {
      var data = {name: req.body.name, age: req.body.age};
      res.status (200).render ('echo', data);
      return callback (null);
    }
  };
}
```

As shown in the code snippet above, we first validate the name and
age input values. Next, we sanitize the age. Last, we render the 
`echo` view using the name and age provided as input values. The example
also illustrates that validation and sanitization are optional, but
the execute property is required.

## Single-action Controller

A single-action controller is a one that defines a single binding method.
The binding method of a single-action controller is inferred, and therefore
must be well-defined. In Blueprint, the method is named `__invoke`. Here is
the `HelloWorldController` above written as a single-action controller.

```javascript
HelloWorldController.prototype.__invoke = function (args) {
  return function (req, res) {
    // add implementation here
  };
}
```

Single-action controllers are bound at the router by not including a
method when defining the binding reaction. For example:

```javascript
module.exports = {
  // ...
  
  '/helloworld': {
    get: { action: 'HelloWorldController' }
  }
};
```

Happy Coding!