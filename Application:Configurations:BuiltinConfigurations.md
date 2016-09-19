Built-in Configurations
=======================

The following are built-in configurations for a Blueprint.js 
application:

* [Application Configuration](#application-configuration)
* [Server Configuration](#server-configuration)
* [Database Configuration](#database-configuration)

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
    passport   : {  
      session: {
        // enabled if optional session middleware enabled; see 
        // options for passport.session ()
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
  }
};
```

Database Configuration
----------------------

The database configuration defines how to configure the underlying 
mongoose connection used when connecting to mongodb. See 
[mongoose connections](http://mongoosejs.com/docs/connections.html) for 
more details. Future iterations will support multiple database connection
configurations.

### Location

    database.config.js

### Definition

```javascript
module.exports = exports = {
  connstr:        // database connection string

  options : {
    // options passed to mongoose.connect ()
  }
};
```
