## Overview

[Blueprint.js](https://github.com/onehilltech/blueprint) has a built-in messaging
frameworks that allows you to design asynchronous and reactive web application.
The messaging framework is similar to [events in Node.js](https://nodejs.org/api/events.html),
but events are handled asynchronously. This design approach allows controllers to 
fire off events without waiting to commence background tasks, returning control
as quick as possible to the client.

The messaging framework consists of [messengers](#sending-messages-to-listeners)
and [listeners](#defining-listeners-to-receive-messages). 

One key feature of the messaging framework is messengers can communicate with 
listeners in different Blueprint.js modules (i.e., inter-module communcation). 
This allows modules to be loosely coupled with other modules in an application.
It also allows listening modules to react to module events without the source 
module knowing the listening module is dependent on its behavior. 

## Location

It varies depending on the part of the messaging framework used.

## Sending events to listeners

You access the messaging framework through `blueprint.messaging`.

```javascript
var blueprint = require ('@onehilltech/blueprint')
  , messaging = blueprint.message
  ;

```

To send an message to one or more registered listeners, use the `emit(ev, [, ...args])` method.

```javascript
messaging.emit ('example-event', arg1, args);
```

## Defining listeners to receive events

Listeners are functions that receive events published by messengers. In most cases, a
listener will only register to receive one type of event. There are two kinds of listeners
in Blueprint.

1. System-level listeners
2. Application-level listeners

### System-level listeners

System-level listeners are listeners that reside outside of any of the application-level
components, such as routers, controllers, etc. System-level listeners are located in 
`app/listeners`.

To create a system-level listeners, create a directory in `app/listeners` that has the 
same name as the event of interest. For example, `app/listeners/app.init` will contain 
listeners that subscribe to the `app.init` event.

Next, create a file that will contain the listener, and export from the file a single
function. This function will correspond to the entry point for the listener. The
number of parameters the function is expected to have maps to the number of arguments,
in addition to the event name, passed to the `emit()` function.

```javascript
// app/listeners/app.init/console.js

module.exports = (app) => {
  console.log (`application is initialized: ${app.appPath}`);
}
```

Inside the function, just implement what should happen when the listener receives
an event. In our example above, we are going to print that the application is initialized.

Now, whenever the `app.init` event is emitted, the message above will be printed
to the console.

### Application-level listeners

Application-level listeners are listeners defined in application-level components, such
as a router or controller. Application-level listeners are implemented in a similar manner
as system-level listeners. The main difference is that application-level listeners require
manual registration unlike system-level listeners. System-level listeners are registered
by calling `blueprint.messaging.on(event, listener)`.

As shown in the example below, we are registering a listener for the `app.init` event. It
has the same implementation as the system-level listener, but we are registering the listener
in the controller's constructor.

```javascript
// app/controllers/MapsController.js

const blueprint  = require ('@onehilltech/blueprint')
    ;

function MapsController () {
  blueprint.messaging.on ('app.init', this.didAppInit.bind (this));
}

blueprint.controller (MapsController);

MapsController.prototype.didAppInit = function (app) {
  // load map api key from google.config.js.
  this._mapClient = require ('@google/maps').createClient ({key: app.configs.google.maps.apiKey});
};

module.exports = MapsController;
```

## Pre-defined Events

[Blueprint.js](https://github.com/onehilltech/blueprint) has several built-in events emitted
by the application framework.

| Event        | Description |
|--------------|-------------|
| `app.init`   | Emitted when the application is initialized |
| `app.start`  | Emitted when the application has started |