#### Testing a GET
```gherkin
Given a 'GET' request
Given the request has header 'Content-Type'='application/json'

When the request is sent to '/resources/1'

Then the server responds with status code '200'
Then the response body matches '{"name":"Rob","status":"active"}'
Then the response has header 'Content-Type'='application/json'
```

#### Testing a POST
```gherkin
Given a 'POST' request
Given the request has header 'Content-Type'='application/json'
Given the request body is 
"""
{"name":"Rob", "update":"yes"}
"""

When the request is sent to '/resources'

Then the server responds with status code '201'
Then the response body matches '{"id":10, "name":"Rob","status":"active"}'
Then the response has header 'Content-Type'='application/json'
```

#### Testing a PUT
  Scenario: Perform a PUT request

    Given the http mock endpoint 'post_endpoint' for method 'PUT' on path '/resources'
    Given the http mock endpoint 'post_endpoint' expects request header 'Content-Type'='application/json'
    Given the http mock endpoint 'post_endpoint' responds with body '{"id":10, "name":"Rob","status":"active"}'
    Given the http mock endpoint 'post_endpoint' responds with header 'Content-Type'='application/json'
    Given the http mock endpoint 'post_endpoint' responds with status code '200'
    Given the http mock endpoint 'post_endpoint' is made available

    Given a 'PUT' request
    Given the request has header 'Content-Type'='application/json'

    When the request is sent to '/resources'

    Then the server responds with status code '200'
    Then the response body matches '{"id":10, "name":"Rob","status":"active"}'
    Then the response has header 'Content-Type'='application/json'
```