This guide will teach you how to build a simple app using Blueprint from scratch.

We'll cover these steps:

1. Installing Blueprint.
1. Creating a new application.
1. Defining a route.
1. Defining a controller action.
1. Writing a UI component.
1. Building your app to be deployed to production.

## Installing Blueprint

You can install Blueprint with a single command using `npm`. Type this command into your terminal:

    npm install -g @onehilltech/blueprint-cli

## Create a New Application

Once you've installed Blueprint CLI via npm, you will have access to a blueprint command 
in your terminal. You can use the `blueprint new` command to create a new application.

    blueprint new helloworld

This one command will create a new directory called `helloworld` and set up a new Blueprint 
application inside of it. Out of the box, your application will include:

* A fully functional [Express.js](http://expressjs.com/) server application.
* The Blueprint [MongoDB module](https://github.com/onehilltech/blueprint-mongodb) for integrating with MongoDB.

Now, let's make sure everything is working properly. Change into the application 
directory `helloworld` and start the application server:

    cd helloworld
    node ./app

> To stop the server at any time, type Ctrl-C in your terminal.

Open you Web browser, and go to http://localhost:5000. You should see the following
text in your browser:

    Cannot GET /

You are getting this error because the default index route `/` is not defined. Now,
go to the url http://localhost:5000/helloworld. Now, your browser should show a page
with a single HTML input.

Congratulations! You just created and booted your first Blueprint app.

## Define a Route

Let's update the application to show a complete list of the names entered
into the form, and allow you to clear the list of names. 

To do that, we first need to create several routes. For now, let's assume
route are different pages that you can view in the application. 

The routes for the application are located in `app/routes`. The current 
application should have a router file named `MainRouter.js`. Let's open
`MainRouter.js` and make some updates.

The current routes in this file allow you to input a name, and display it. 
This means we already have a route for adding a new name to the application.
We just need to save it for future use. We, however, do not have a way to 
clear previously entered names.

Add the following text to the `/helloworld` route:

```javascript
'/clear': {
  get: { action: 'HelloWorldController@deleteNames'}
}
```

The code above is defining the new route `/helloworld/clear` that supports the 
`GET` HTTP method (i.e., the kind of HTTP request that URL in your browser makes).

Your `MainRouter.js` file should look like the following:

```javascript
module.exports = exports = {
  '/helloworld' : {
    get  : { view   : 'helloworld.pug' },
    post : { action : 'HelloWorldController@echoName'},

    '/clear': {
      get: { action: 'HelloWorldController@deleteNames'}
    }
  }
};
```

Now, let's restart the application server.

    Crtl+C
    node ./app

This time, the application server should not start. It will generate the following
error message:

    Error: controller HelloWorldController does not define method deleteNames

The error occurs because the new route we added expects the `HelloWorldController`
to implement a method named `deleteNames`. Now, let's update the `HelloWorldController`
with the missing action so we can run the application server.

## Define the Controller Action

The new route we created `/helloworld/clear` needs a controller action to 
function. Per our definition, the router is looking for `deleteNames` on the
`HelloWorldController`.

Open `app/controllers/HelloWorldController.js`, and add the following empty
method to the file:

```javascript
HelloWorldController.prototype.deleteNames = function () {
  return function (req, res) {
    res.status (200).send ('all clear!')
  };
};
```

Each controller method is expected to return either an 
[Express.js router function](http://expressjs.com/en/starter/basic-routing.html)
function, or an [Blueprint VaSE object](https://github.com/onehilltech/blueprint/wiki/Application%3AControllers#validate-sanitize-and-execute-vase-approach) that allows you to validate, sanitize,
and execute the request. The `req` parameter is the 
[request object](http://expressjs.com/en/4x/api.html#req), and
the `res` parameter is the [response object](http://expressjs.com/en/4x/api.html#res).

Now, restart your application server, and the previous error will not appear. Open
your browser and go to http://localhost:5000/helloworld/clear. Your browser will
display the following text:

    all clear!

Unfortunately, this not the behavior we want for this controller method. The
clear method needs to clear the list of name previously entered. But, we have
not updated the controller to accumulate names. 

First, we need to accumulate all the names entered. Add this line before
the constructor function:

    let names = [];

This array will be used to accumulate entered names. For each name entered, 
we are going to push the name onto the end of the `names` array.

Now, update the `echoName` method to push the entered name onto the `names` 
array.

```javascript
HelloWorldController.prototype.echoName = function () {
  return function (req, res) {
    // add the name to the end of the array.
    names.push (req.body.name);

    return res.render ('helloworld.pug', {name: req.body.name});
  };
};
```

Remember, `echoName` is called by a `POST` HTTP request, and name of the
input with the entered name is `name`. We can therefore access the entered
name via `req.body.name`.

Let's update the `deleteNames` method. This method needs to clear the list 
of names.

```javascript
HelloWorldController.prototype.deleteNames = function () {
  return function (req, res) {
    // reset the array of names
    names = [];
    
    res.status (200).send ('all clear!')
  };
};
```

The route `http://localhost:5000/helloworld/clear` will now clear the names, but
the page shows `all clear`. There is no way for us to enter new names on the 
page since that is at http://localhost:5000/helloworld. 

So, instead of returning a text response from the server for 
http://localhost:5000/helloworld/clear, we should redirect the browser to 
http://localhost:5000/helloworld. Let's update the code to perform this redirection.

```javascript
HelloWorldController.prototype.deleteNames = function () {
  return function (req, res) {
    // reset the array of names
    names = [];
    
    // redirect to /helloworld so we can enter more names
    res.redirect ('/helloworld');
  };
};
```

Restart the application server. 

Go to http://localhost:5000/helloworld/clear.

It will redirect to http://localhost:5000/helloworld. You can also enter names, but
you will notice the current UI does not show our input history.

## Implement the UI

We want to show our input history, which we are tracking using the `names` variable
in `HelloWorldController`. The current UI for `/helloworld`, which is located in
`app/views/helloworld.pug`, does not support this feature.

So, let's add it!

The application server is using the [Pug](https://pugjs.org) template engine. You,
however, are not limited to only using Pug. Blueprint.js uses [Consolidate.js](https://github.com/tj/consolidate.js/), which supports many template engines, such
as Handlebars and EJS.

> See [[Application:Views]] for more information on using different template engines
> with Blueprint.js.

First, we need to pass the `names` to the template so we can generate a list of 
names. Update the `echoName` method on `HelloWorldController` with the following
code:

```javascript
HelloWorldController.prototype.echoName = function () {
  return function (req, res) {
    names.push (req.body.name);

    // ADDED: Pass the names variable to the template.
    return res.render ('helloworld.pug', {name: req.body.name, names: names});
  };
};
```

Next, we need to update `helloworld.pug` to display the list of names. Add the following
code to the end of the file. Be sure to keep the indentation.

```pug
            h3 History

            p
                a(href="/helloworld/clear") Clear history

            if names
                ul
                    each item in names
                        li= item
```

Now, the names will show up in the history list when you submit it.

## Finishing Touches

Up to this point, we have updated the application to show the history of 
submitted names. The application works as expected until we manually 
return to `/helloworld`. On first viewing, the history is blank. It is
not until we submit our first name do we see our history, including the
names we entered in the past.

We experience this behavior because `GET /helloword` (see `MainRouter.js`)
returns a template view. It does not render the template with the `names`
variable.

Update the `GET` method for `/helloworld` with the following code:

    get  : { action : 'HelloWorldController@index' }

Then, update `HelloWorldController` with the following code:

```javascript
HelloWorldController.prototype.index = function () {
  return function (req, res) {
    return res.render ('helloworld.pug', {names: names});
  };
};
```

Now, when we return to http://localhost:5000/helloworld, the history
will show.

## Running Production Application

The application is currently running in development mode. To run the application
in production, just set the Node.js environment:

    NODE_ENV=production node ./app
