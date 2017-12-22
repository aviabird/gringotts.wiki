When API is called for gateway the response need to be parsed and given 
to user in generic form. Each gateway will implement ResponseHandler
module in the gateway. It will take input of HTTPoison library output
for parsing and will return gateway specific information with raw response.

This module will have single public method which will parse the method:

ResponseHandler.parse(HTTPoison.Response) :: {:ok | :error, Gringotts.Response}

## Response Return
Response module should return tuple with 2 elements.

{:ok, Gringotts.Response}

{:error, Gringotts.Response}

***

When a request is made following scenarios may occur
* Successful request with 200 status code:
  * Request was successful **{:ok, Gringotts.Response}**
  * Request with some error **{:error, Gringotts.Response}**
* Failed request with 4xx, 5xx status code **{:error, Gringotts.Response}**
* Request failed due to network

## TODO

* Generic response parsing
* Finalize return type on network failure



