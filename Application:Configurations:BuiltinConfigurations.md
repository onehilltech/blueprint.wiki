Built-in Configurations
=======================

The following are built-in configurations for a Blueprint.js 
application:

* [Application Configuration](#application-configuration)
* [Server Configuration](#server-configuration)

Application Configuration
--------------------------

The application configuration contains properties for configuring the 
application at run-time.

### Location

    app.config.js

### Definition

```javascript
module.exports = exports = {
  name:  `name-goes-here`     // name of the application
}
```

Server Configuration
---------------------

The server configuration details how to configure the underlying
[Express.js](https://expressjs.com) framework, including its middleware. 
The ordering of the integrated middleware does not matter as 
[Blueprint.js](https://github.com/onehilltech/blueprint) initializes it 
in order of best practices.

### Location

    server.config.js

### Definition

```javascript
module.exports = exports = {
  // The different protocols accepted by the server
  protocols: { 
    http: {
      port: 8080    // Default is 5000 if no http present
    }
    https: {
      // See https.createServer valid options
    }
  },

  // Middleware loaded by the server. The following middleware are always
  // loaded by default, which you can only change the options used when 
  // loading the middleware:
  //
  // = morgan (format, options)
  // = bodyParser ({json: {}, urlencoded: {extended: false}})
  // = validator ({})
  //
  // The following middleware are integrated, but only enabled if a 
  // configuration is defined:
  //
  // = cookies
  // = session
  // = passport

  middleware : {
    validator  : { 
      // see options for express-validator
    },
    bodyParser : { 
      // See options for each factory in body-parser. Each factory is 
      // a property, and options for the factory make up the object.

      json: {  
        // options for the json factory
      }

      // ...
    },
    passport: {  
      // Include if using sessions in passport. See for more details on
      // sessions in Passport.js:
      //
      //    http://passportjs.org/docs/configure
      //
      session: {  
        serializer: function (user, done) { /* convert user model to id */ },
        deserializer: function (id, done) { /* convert id to a user model */ }
      }     
    },

    morgan: {
      format: 'dev',    // format passed to morgan constructor
      options: {        
        // see options for morgan constructor   
      }
    },

    session: {
      // see options for express-session
    }
  },
 
  // Optional: Add custom middleware to the application. Each entry in
  // the array is a Express middleware function.   
  custom: [

  ],

  // Optional: Add static routes to the application. Each entry in the 
  // array is either an absolute path or a path relative to the app/ 
  // path.

  statics: [
    '../public_html',
    '/path/to/static/files'
  ]
};
```
