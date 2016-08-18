### Overview

Views are templates dynamically generated on the server, and then sent to the client.

### Location

All views are located in `app/views` directory.

### Defining a view

[Blueprint](https://github.com/onehilltech/blueprint) uses 
[consolidate.js](https://github.com/tj/consolidate.js) template engine. 
This means views can be defined using any template engine support by 
[consolidate.js](https://github.com/tj/consolidate.js), such as:

* [ejs](https://github.com/visionmedia/ejs)
* [mustache](https://github.com/janl/mustache.js)
* [pug](https://github.com/pugjs/pug)

### Using the view

There are two approaches to use a view. First approach is to specify the
view within a router. 

```javascript

```

This approach is good if you have a static view.

The second approach is the manually render the view from the controller
as the response as shown in the example below.

```javascript

```

The second approach is the current approach in [Express.js](https://expressjs.com),
and is good when rendering a template based on dynamic data.

Happy Coding!