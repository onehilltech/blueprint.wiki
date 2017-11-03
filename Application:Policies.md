Policies are a set of rules that determine if a request is authorized. If the policy
passes for the request, then the request is executed. If the policy fails for the 
current request, then the request is rejected. The rejected request will return 403,
unless the policy elects to return a different status code.

## Location

All policies are located in `app/policies` directory.

## Defining a Policy

Policies are a single `function(req, callback)` exported from the policy file. 

```javascript
// app/policies/ip.js

/**
 * This policy checks the ip address of the client making the request. We
 * only want to accept request from certain ip addresses.
 */
module.exports = function (req, callback) {

};
```

The implementation of the exported function is designed to authorize the request. For
example, an `Bearer` policy would authorize the token in the `Authorization` http
header. Likewise, a policy may check that the person making a request is an adminstrator
of the resource. 

In the example above, the policy will only permit request from certain ip addresses.

The `callback (err, truth, message)` method is used the determine the success or failure of a policy.

* `err` - Error object if an error occurs during evaluation.
* `truth` - `true` if the policy passes; and `false` if the policy fails.
* `message` - Error message if the policy fails.

Here is the complete implementation of the ip address policy:

```javascript
// app/policies/ip.js

/**
 * This policy checks the ip address of the client making the request. We
 * only want to accept request from certain ip addresses.
 */
module.exports = function (req, callback) {
  callback (null, req.ip === '50.18.212.157', 'We do not accept requests from this ip address.'); 
};
```
