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

## Passing Parameters to Policies

In the example above, the policy is hard-code to a specific ip address. This, however, 
is not practical because it means that we cannot use the policy for other ip address.
We therefore need a way to pass the ip address to the policy so the policy is portable.

To pass parameters to a policy, just add the parameters before the `req` parameter
in the policy function definition. Here is our example from above with a configurable
ip address:

```javascript
// app/policies/ip.js

/**
 * This policy checks the ip address of the client making the request. We
 * only want to accept request from certain ip addresses.
 */
module.exports = function (ip, req, callback) {
  callback (null, req.ip === ip, 'We do not accept requests from this ip address.'); 
};
```

## Including Policies in Your Application

Policies are included in an application by adding them to the router. The reason
we add policies to the router is that a controller action may be exposed via different
routes, and the routes may require different policies to access it. Placing the policies
on a controller would limit our ability to port controllers across different context and
application domains.

To add the policy to a route, just use the `policy` property.

```javascript
module.exports = {
  '/messages': {
    get: { action: 'MessageController@getMessages', policy: 'ip'}
  }
};
```

As you see in the example, we are using the `ip` policy to authorize access to the
`MessageController@getMessages`. If you recall, however, we need to pass an ip address
to the `ip` policy. Attaching the policy to the route this way works if the policy does
not require any parameters. Since the `ip` policy does require parameters, then we need
to reference it differently.

```javascript
const blueprint = require ('@onehilltech/blueprint')
  , Policy      = blueprint.Policy
  ;

module.exports = {
  '/messages': {
    get: { action: 'MessageController@getMessages', policy: Policy.check ('ip', '50.18.212.157')}
  }
};
```

### Specifying an policy as optional

If a policy is not found, then the framework will display an error. There are scenarios, however,
when you may want a policy to be optional. For example, a blueprint module may allow a user to 
configure an optional password strength policy that evaluates the strength of a new password 
before accepting it as a replacement for the old password.

To declare a policy as optional, just prepend a question mark to the name of the policy
in the router definition.

```javascript
const blueprint = require ('@onehilltech/blueprint')
  , Policy      = blueprint.Policy
  ;

module.exports = {
  '/messages': {
    get: { action: 'MessageController@getMessages', policy: Policy.check ('?ip', '50.18.212.157')}
  }
};
```

Now, the `ip` policy is optional. Meaning, if the policy is found in `app/policies`, then it will
be applied to the route. If the policy is not found, then it will not generate an error message.

## Composing Policies from Other Policies

There are scenarios where you many need to define a policy from a set of policies. For 
example, requiring all policies to pass before authorizing access, or requiring some 
of the policies to pass before authorizing access.

Blueprint provides several composition functions to support policy composition:

* `Policy.all`
* `Policy.allSync`
* `Policy.some`
* `Policy.someSync`

Each composition from takes an array of policies. Each item in the policy list
can be the name of the policy, or a policy `function(req, callback)`.

## Policies for Resources

It is possible to defined policies for resources. Defining these policies, however,
is a special case. There are two ways to define policies for a resource:

1. Automatic loading
2. Manual loading

### Automatically loading resource policies

Automatic loading of resource policies occurs when a policy for a particular
action on a resource is found the `app/policies` directory. 

Say for example, we have a resource named `message`. You can automatically 
load resource for each of the allowed actions by creating a directory named
`app/policies/message`. Then, add a policy file that has the same name as the
resource action you are authorizing. For example, let's assume that the message
resource allows `[create,delete,getOne,getAll]`. We would then have the following
directory structure:

```
app/policies/message/create.js
app/policies/message/delete.js
app/policies/message/getOne.js
app/policies/message/getAll.js
```

Each file will export a policy function that is executed each time a request for
the corresponding action enter the application. The advantage of this approach is 
that an application can rewrite policies for resources defined in 
[[Blueprint modules|Application:Modules]].

> If the resource has a namespace, then the resource directory will be a child
> of the namespace directory (e.g., namespace=custom; app/policies/custom/messages)
>

### Manually loading resource policies

Coming Soon!
