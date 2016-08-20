### Overview

Controllers define the business-logic of the application, and connect routes to the models.
 
### Location

All views are located in `app/controllers` directory.

### Defining a controller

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

HelloWorldController.prototype.getHomePage = function () {
  // return handler definition
}

// blueprint.controller () is a helper method for defining a controller. 
// The second parameter is optional if base class is blueprint.BaseController.

blueprint.controller (HelloWorldController /*, blueprint.BaseController*/);

module.exports = exports = HelloWorldController;
```

### Binding Methods on a Controller

Binding methods on a controller are methods designated for binding to 
routes. Using the source code above, let's assume `getHomePage` is a
binding method. There are two methods for implementing binding methods
in [Blueprint.js](https://github.com/onehilltech/blueprint). The elected
approach is defined by the value returned by the binding method.

**Simple**. The simple binding method is to return either a Express.js
[middleware function](https://expressjs.com/en/guide/writing-middleware.html), 
or an array of Express.js 
[middleware functions](https://expressjs.com/en/guide/writing-middleware.html). 

```javascript
HelloWorldController.prototype.getHomePage = function () {
  return function (req, res) {
    // add implementation here
  };
}
```

**Validate, sanitize, execute**. The preferred method is to return an object
that allows you to validate, sanitize, and execute a request. This method
is specific to the [Blueprint.js](https://github.com/onehilltech/blueprint)
framework. It originated from the need to:

1. Validate input data (e.g., query, body, and params),
2. Sanitize the input data by converting it from a string to a type-specific
   variable, such as an Integer, or ObjectId.
3. Execute the request if validation and sanitization passes.

Unfortunately, completing the steps above would either lead to nested
code with multiple return locations, or implementing the same blueprint in 
each binding method. [Blueprint.js](https://github.com/onehilltech/blueprint) 
address this problem by allowing binding methods to return an object where 
each concern is separate. Likewise, [Blueprint.js](https://github.com/onehilltech/blueprint) 
uses [express-validator](https://github.com/ctavan/express-validator), which 
simplifies the validation and sanitization process.

```javascript
HelloWorldController.prototype.echoInput = function () {
  return {
    /**
     * The callback function returns either null to signify no error,
     * or an object (e.g., an Error object or regular object object) to
     * signify an error. 
     *
     * If there is a validation error, then status code 400 is returned to
     * the client.
     *
     * Can use blueprint.errors.HttpError to control status code and 
     * error message.
     */
    validate: function (req, callback) {
      req.checkBody ('name', 'Missing name parameter').notEmpty ();
      req.checkBody ('age', 'Missing age').notEmpty ().isInt ({min: 0});
      return callback (req.validationErrors (true));
    },

    /**
     * The callback function returns either null to signify no error,
     * or an object (e.g., an Error object or regular object object) to
     * signify an error. 
     *
     * If there is a sanitization error, then status code 400 is returned to
     * the client.
     *
     * Use blueprint.errors.HttpError to control status code and error 
     * message.
     */
    sanitize: function (req, callback) {
      req.sanitizeBody ('age').toInt ();
      return callback (null);
    },

    /**
     * The callback function returns either null to signify no error,
     * an Error object to signify an error. 
     *
     * Use blueprint.errors.HttpError to control status code and error 
     * message.
     */
    execute: function (req, res, callback) {
      res.status (200).render ('echo', req.body);
      return callback (null);
    }
  };
}
```
