
## Integration Testing

```javascript
// MessageRouterTest.js

var blueprint = require ('@onehilltech/blueprint')
  , testing   = blueprint.testing
  , request   = require ('supertest')
  , expect    = require ('chai').expect
  ;

var appPath = /* location of Blueprint.js app */ ;
 
describe ('MessageRouter', function () {
  before (function (done) {
    testing.createApplicationAndStart (appPath, done)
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