A request is an HTTP message sent from a client to the server, and has a corresponding
response. When you process a request, there are several actions (or operations) that you
should (or will) perform against all request. For example:

1. You should validate all data on a request to ensure that the data
is valid. For example, checking that query parameter `date` is indeed
a date.

2. You may sanitize the data since data in the request, e.g., body, query, and
params, is of type `string`. For example, you may convert the validated `date`
query parameter to a JavaScript `Date` object.

3. You may want to control access to a specific route, and do not want to add 
the code for controlling such access to the controller.

Because of these design and implementation needs, Blueprint provides several hooks
that allow you specialize what happens at different points in the workflow. The
workflow for all request is as follows:

1. **Validation.** First, the request is validate. At this point in the workflow, 
the application has the opportunity to validate the data on the request.

2. **Sanitization.** Secondly, the request is sanitized. At this point in the workflow, 
the application has the opportunity to convert the string data to more type-specific data.

3. **Authorization.** Third, the request is authorized. At this point in the workflow, 
the application has the opportunity to reject the request is the request lack the 
proper credentials, or state. This is handled by [[policies|Application:Policies]].

4. **Execution.** Lastly, the request is executed. At the point in the workflow, 
the application can assume the request has valid data and allowed. This means the
application can focus on what needs to happen to fulfill the request, and not 
couple with code outside this concern, i.e., separation of concerns.
 