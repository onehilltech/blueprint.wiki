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

    apps/configs/app.config.js

### Definition

```javascript
module.exports = exports = {
  name:  `name-goes-here`     // name of the application
}
```

Server Configuration
---------------------

The server configuration details how to configure the underlying
Express.js framework, including its middleware. 

### Location

    apps/configs/server.config.js

### Definition

```javascript
 protocols: {                      // The different protocols accepted
    http: {
      port: 8080                   // Default is 5000 if no http present
    }
    https: {                       // See https.createServer valid options
      
    }
  },

  middleware : {
    validator  : { },
    bodyParser : { json : { } },
    passport   : {  },

    morgan: {
      format: 'dev',
      immediate: true
    },

    session: {
      cookie: {
        secure: false
      },
      secret: "123abc",
      resave: true,
      saveUninitialized: true
    }
  }
```

Database Configuration
----------------------

### Location

    apps/configs/database.config.js

### Details
