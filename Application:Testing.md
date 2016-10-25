## Overview

Blueprint.js provide a testing module that makes it easier to 
start an application, and test different routes.

## Location

```javascript
blueprint.testing
```

## Writing an Integration Testing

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

  describe ('GET /messages', function () {
    it ('should get all message in the database', function (done) {
      // Use supertest to make a request and check response.

      request (blueprint.app.server.app)
        .get ('/messages')
        .expect (200, done);
    });
  });
});
```