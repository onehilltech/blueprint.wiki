Every [Blueprint.js](https://github.com/onehilltech/blueprint) application 
has the option of enabling [Passport.js](http://passportjs.org/) 
to handle authentications. This tutorial will show you how to enable 
[Passport.js](http://passportjs.org), authenticate users, and protect 
different routes using username and passwords.

## Define your User model

First, we are going to create a User model to store the username and
password for the different users that access the application. The user
models will be stored in MongoDB.

```javascript
// app/models/User.js

var mongodb = require ('@onehilltech/blueprint-mongodb')
  ;

var schema = new mongodb.Schema ({
  username: {type: String, required: true},
  password: {type: String, required: true}
)};

// other definitions on the schema

module.exports = mongodb.model ('user', schema, 'blueprint_users');
```

## Configure server to support sessions

Next, we need to enable sessions in `server.config.js`. This is because local
login in Passport.js uses sessions to serialize/deserialize the user id to/from
the current session. We therefore need to specify how to serialize/deserialize users 
to/from the session. Update `server.config.js` as follows:

```javascript
var blueprint = require ('@onehilltech/blueprint')
  ;

// We are going to resolve the User model after the application has
// be initialized. So, let's register for the `app.init` event and 
// get the User model from the application parameter.

var User;

blueprint.messaging.on ('app.init', function (app) {
  User = app.models.User;
});

module.exports = {
  // ...

  middleware : {
    // ...

    passport: {
      session: {
        // We just need to serialize the user id to the session since we
        // will use the id to deserialize the user from the database.

        serializer: function (user, done) {
          return done (null, user.id);
        },

        deserializer: function (id, done) {
          User.findById (id, done);
        }
      }
    },

    session: {
      secret: 'ssshhhhh',
      resave: false,
      saveUninitialized: true,
      cookie: { secure: false }  // set to true for https://
    }
  }
};
```

## Install authentication strategy

[Blueprint.js](https://github.com/onehilltech/blueprint) does not install 
any authentication strategies by default. This is because Passport.js
supports many different authentication strategies, and it is hard to know 
what strategy you will want to use in your application. Since we are using 
authenticating the username/password via our database, we need to install the 
[local authentication strategy](https://github.com/jaredhanson/passport-local):

    npm install passport-local --save

## Enable authentication strategy in Passport.js

Now, that we have installed the local authentication strategy, we need to 
install it in Passport.js. We do this by listening for the `app.init` event
and installing the local strategy.

```javascript
// app/listeners/app.init/initPassport.js

var passport      = require ('passport')
  , LocalStrategy = require ('passport-local').Strategy
  ;

module.exports = initPassport;

function initPassport (app) {
  var User = app.models.User;

  var opts = {usernameField: 'username', passwordField: 'password', session: true};
  passport.use (new LocalStrategy (opts, authorize));

  function authorize (username, password, done) {
    User.findOne ({ username: username }, function (err, user) {
      if (err) { return done (err); }
      if (!user) { return done (null, false); }
      if (user.verifyPassword (password)) { return done (null, false); }
      return done (null, user);
    });
  }
}
```

## Define the authentication routes

Now, let's define our login page route. This is the page the user will
be redirected to if they are not logged into the system.

```javascript
// app/routers/LoginRouter.js

var passport = require ('passport')
  ;

module.exports = {
  '/login': {
    // retrieve the login view
    get: {view: 'login.handlebars'},

    // handle the login process
    post: {
      before: [passport.authenticate ('local', {failureRedirect: '/login'})],
      action: 'LoginController@completeLogin'
    }
  },
  
  '/logout': {
    // handle links to logout
    get: {action: 'LoginController@logout'}
  }
};
```

## Define the authentication controller

The router needs to bind to the `LoginController@completeLogin` and
`LoginController@logout` actions. So, let's create this controller and 
the corresponding actions.

```javascript
// app/controllers/LoginController.js

var blueprint = require ('@onehilltech/blueprint')
  ;

module.exports = LoginController;

function LoginController () { 
  blueprint.BaseController.call (this);
}

blueprint.controller (LoginController);

/*
 * Action responsible for completing the login process. It will redirect
 * the user to a page about themselves. :-)
 */ 
LoginController.prototype.completeLogin = function () {
  return function (req, res) {
    // If this function gets called, authentication was successful.
    // `req.user` contains the authenticated user.
    res.redirect ('/dashboard');
  }
};

/*
 * Action responsible for completing the logout process. It will redirect
 * the user to the login page.
 */ 
LoginController.prototype.logout = function () {
  return function (req, res) {
    req.logout ();
    res.redirect ('/login');
  }
};
```

## Protect routes on the application

We can now protect different routes on the application by checking if the
user is logged in. If they are logged in, then we let them continue. Otherwise,
we redirect them to the login page. Here is an example for protecting the 
`/dashboard` route.

```javascript
// app/routers/DashboardRouter.js

function isLoggedIn (req, res, next) {
  // if user is authenticated in the session, carry on
  if (req.isAuthenticated ())
    return next ();

  // if they aren't redirect them to the login page
  res.redirect ('/login');
}

module.exports = {
  '/dashboard': {
    use: isLoggedIn,
    
    // rest of definition
  }
};

```

Happy Coding!