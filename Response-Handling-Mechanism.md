# Response Handling
As of now we will be having **ResponseHandler per Gateway**.
Need to discuss if response handling per can be made Generic.

This module will have single public method which will parse the method:

ResponseHandler.parse(term)

## Response Return
Response module should return tuple with 2 elements.

Need to discuss return type of tuple for N\W failure.
 
{:ok, Gringotts.Response}

{:error, Gringotts.Response}

***

When a request is made following scenarios may occur
* Successful request with 200 status code:
  * Request was successful **{:ok, Gringotts.Response}**
  * Request with some error **{:error, Gringotts.Response}**
* Failed request with 4xx, 5xx status code **{:error, Gringotts.Response}**
* Request failed due to network




