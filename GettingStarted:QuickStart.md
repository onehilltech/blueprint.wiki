This guide will teach you how to build a simple app using Blueprint from scratch.

We'll cover these steps:

1. Installing Blueprint.
1. Creating a new application.
1. Defining a route.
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