Policies are a set of rules that determine if a request is authorized. If the policy
passes for the request, then the request is executed. If the policy fails for the 
current request, then the request is rejected. The rejected request will return 403,
unless the policy elects to return a different status code.

## Location

All policies are located in `app/policies` directory.

## Defining a Policy

Policies are a single `function(req, callback)` exported from the policy file. The
implementation of the exported function is designed to authorize the request. For
example, an `Bearer` policy would authorize the token in the `Authorization` http
header. Likewise, a policy may check that the person making a request is an adminstrator
of the resource. 