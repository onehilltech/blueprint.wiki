## Overview

Routers define the paths accessible to a client, and direct client requests to
methods on a [[controller|Application:Controllers]]. 

## Location

All routers are located in `app/routers` directory. Router files must have the 
suffix `Router.js`. Routers can be located in subdirectories, which becomes the
base path for its routes. For example, `app/routers/v1/CommentsRouter.js` 
will have a base path of `/v1`.

## Defining a router

Routers are defined by exporting an object that contains the blueprint for 
building and integrating the router into the application. 

### Paths

Paths are keys in the object definition that begin with `/`. The
value of a path can be one of the following:

* An [Express.js middleware](https://expressjs.com/en/guide/writing-middleware.html) function;
* An array of [Express.js middleware](https://expressjs.com/en/guide/writing-middleware.html) functions; or
* An object definition

In the object definition case, the object defines the allowed HTTP methods
(e.g., get, put, post, or delete), and additional paths. HTTP methods must
define a reaction object. The reaction object can either return a view, or
call a method on a controller.

```javascript
// app/routers/ExampleRouter.js

var cors = require ('cors')
  , passport = require ('password')
  ;

module.exports = exports = {
  /* single function */
  '/v1': cors (),

  /* array of functions */
  '/v2': [
    cors (),
    passport.authenticate ('bearer', {session: false})
  ],

  '/helloworld': {
    /* Allowed HTTP methods, and reactions */
    get : { view: 'homepage' },
    post: { action: 'HelloWorldController@echoInput' },  
    
    '/inner': {
      get: { /* reaction goes here */ }
    }
  }
};
```

If the reaction calls a method on controller located in a subdirectory,
then use the fully qualified name of the controller based on its subdirectory
nesting. For example, `echoInput` in `app/controllers/a/b/c/HelloWorldController` 
is referenced as `a.b.c.HelloWorldController@echoInput` in the router definition.

### Passing Options to Controller Methods

It is possible to pass options to the controller methods defined in a reaction.
This is done by adding the `options` property to the reaction definition. Using
the example above, we can pass a `debug` option to the `HelloWorldController@echoInput`
reaction:

```javascript
var cors = require ('cors')
  , passport = require ('password')
  ;

module.exports = exports = {
  '/helloworld': {
    post: { action: 'HelloWorldController@echoInput', options: {debug: true} },  
    
    '/inner': {
      get: { /* reaction goes here */ }
    }
  }
};
```

### Explicit Handling of Parameters

Parameters are dynamic portions of a route that begin with `:`. If a parameter
is part of a path in the router blueprint file, then it will be present on the
`req.params` object. You optionally also specify a reaction to a parameter, similar
to [path](#path) definitions discussed above.

If you explicitly define a reaction for a parameter, the method on the 
controller must return a `function(req, res, next, id)` as expected by 
[Express.js](http://expressjs.com/en/api.html#router.param).
 
The following example shows how to explicitly handle the `messageId` 
parameter.

```javascript
// app/routers/MessageRouter.js

module.exports = exports = {
  ':messageId': { action: 'MessageController@printParam' },

  '/messages': {
    /* Allowed HTTP methods, and reactions */
    get : { action: 'MessageController@getMessages' },
    post: { action: 'MessageController@createMessage' },  
    
    // access: req.params.messageId
    '/:messageId': {
      get   : { action: 'MessageController@getMessage' }
      delete: { action: 'MessageController@deleteMessage' }
    }
  }
};
```

Here is the `printParam` method on `MessageController`:

```javascript
MessageController.prototype.printParam = function () {
  return function (req, res, next, id) {
    console.log (id);
    return next ();
  }
}
```

Happy Coding!