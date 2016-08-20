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

### Parameters

Parameters are keys in the object definition that begin with `:`. 
The value of a parameter is an object. The object either defines the property on
the `req` object to set, or a method on the controller to invoke. In the latter
case, the controller method must return a function suitable for [Express.js router.param]
(https://expressjs.com/en/4x/api.html#router.param).

The following example shows how to define and use the `messageId` parameter.

```javascript
// app/routers/MessageRouter.js

module.exports = exports = {
  ':messageId': { property: 'messageId' },

  '/messages': {
    /* Allowed HTTP methods, and reactions */
    get : { action: 'MessageController@getMessages' },
    post: { action: 'MessageController@createMessage' },  
    
    '/:messageId': {
      get   : { action: 'MessageController@getMessage' }
      delete: { action: 'MessageController@deleteMessage' }
    }
  }
};
```

Happy Coding!