## Overview

Blueprint.js provide a testing module that makes it easier to 
start an application, and test different routes.

## Location

```javascript
blueprint.testing
```

## Writing a Test

Below is an example test using [mocha](https://mochajs.org/), 
[supertest](https://github.com/visionmedia/supertest), and 
[chai](http://chaijs.com/) to test the route `GET /messages`.

```javascript
// MessageRouterTest.js

var blueprint = require ('@onehilltech/blueprint')
  , request   = require ('supertest')
  , expect    = require ('chai').expect
  ;

var appPath = /* location of Blueprint.js app */ ;
 
describe ('MessageRouter', function () {
  before (function (done) {
    blueprint.testing.createApplicationAndStart (appPath, done)
  });

  describe ('/messages', function () {
    describe ('GET', function () {
      it ('should get all messages in the database', function (done) {
        // Use supertest to make a request and check response.

        request (blueprint.app.server.app)
          .get ('/messages')
          .expect (200, done);
      });
    });
  });
});
```