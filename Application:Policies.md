Policies are a set of rules that determine if a request is authorized. If the policy
passes for the request, then the request is executed. If the policy fails for the 
current request, then the request is rejected. The rejected request will return 403,
unless the policy elects to return a different status code.
