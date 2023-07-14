
### 20x Ok Responses
* 200 - Ok with Data;
* 202 - Ok with no Data;

### 40x - client Side Error
* 400 - Requested domain object is not found. Description: Let's say we make a request to show us HTTP Configuration with an ID which does not exist on the server. We returned 400 responses with the Explanation - that the requested object does not exist;
* 401 - Validation Error - if dependent object not found to execute request;
* 404 - Http Resource not found (never used to describe that Domain Object is not found);

### 50x Server-Side Errors