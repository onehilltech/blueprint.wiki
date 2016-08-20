### Overview

Configurations define property values used by the application to configure
its behavior.

### Location

All configurations are located in `app/configs` directory. The configuration
file must have the extension `.config.js`. Environment-specific configurations 
(e.g., NODE_ENV=production) must reside in a subdirectory named after the target
environment (e.g., `app/configs/production`). Environment-specific configurations 
overwrite the values in general-purpose configuration files.

### Defining a configuration

Define a configuration by exporting an object from the configuration file:

```javascript
// app/configs/facebook.config.js
module.exports = exports = {
  api_key: 'api key goes here'
};
```

### Accessing a configuration

You access the configuration though the `app.configs` property. Each configuration
module is a property on `app.configs`.

It is best practice to access `app.configs` after the application is initialized.
This is accomplished by [[listening|Messaging%3AListeners]] for the `app.init` event.
For example, the code snippet below shows how to access the Facebook API
key from the configuration above:

```javascript
// app/controllers/FacebookController.js

// ...

var apiKey;

// Register a listener for the app.init event.
blueprint.once ('app.init', function (app) {
  apiKey = app.configs.facebook.api_key;
});

// ...

```

Happy Coding!