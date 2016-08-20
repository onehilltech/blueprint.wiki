### Overview

Views are text-based responses dynamically generated (or rendered) on the server from a template, and then sent to the client.
 
### Location

All views are located in `app/views` directory.

### Defining a view

[Blueprint](https://github.com/onehilltech/blueprint) uses 
[consolidate.js](https://github.com/tj/consolidate.js) template engine
to render views. This means views can be defined using any template engine 
supported by [consolidate.js](https://github.com/tj/consolidate.js), such 
as:

* [ejs](https://github.com/visionmedia/ejs)
* [mustache](https://github.com/janl/mustache.js)
* [pug](https://github.com/pugjs/pug)

The extension of the view must be equal to the name of the target view engine.
For example, `.ejs` corresponds to [ejs](https://github.com/visionmedia/ejs),
`.mustache` corresponds to [mustache](https://github.com/janl/mustache.js), and
`.pug` or `.jade` corresponds to [pug](https://github.com/pugjs/pug). 

### Using the view

There are two approaches to use a view. First approach is to specify the
view within a router. 

```javascript
module.exports = exports = {
  '/helloworld': {
    get: { view: 'helloworld' }
  }
};
```

The second approach is the manually render the view from the controller
as the response as shown in the example below.

```javascript
HelloWorldController.prototype.getWelcomePage = function () {
  return function (req, res) {
    User.findById (req.user, function (err, user) {
      if (!err) return res.status (500).json ({errors: 'Failed to locate user'});
      if (!user) return res.sendStatus (404);
      return res.status (200).render ('helloworld', user.toJSON ());
    });
  };
}
```

The second approach is the current approach in [Express.js](https://expressjs.com),
and is good when rendering a template based on dynamic data.

### Defining the application view engines

One or more engines must be specified on an [Express.js](https://expressjs.com)
application using the `app.engine(ext, render)` method. 
[Blueprint.js](https://github.com/onehilltech/blueprint) addresses this requirements
by auto-detecting the different kinds of views in the application, including imported 
[Blueprint.js](https://github.com/onehilltech/blueprint) modules, at load-time. It is
therefore important that the [extension of each view matches the target view engine](#defining-a-view).

Happy Coding!