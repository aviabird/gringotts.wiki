# Response Handling
As of now we will be having **ResponseHandler per Gateway**.
Need to discuss if response handling per can be made Generic.

# Response handler should return tuple 
{:ok, Gringotts.Response}

{:error, Gringotts.Response}

