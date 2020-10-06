#### Testing a GET
```gherkin
Scenario: Perform a GET request

  Given a 'GET' request
  Given the request has header 'Content-Type'='application/json'

  When the request is sent to '/resources/1'

  Then the server responds with status code '200'
  Then the response body matches '{"name":"Rob","status":"active"}'
  Then the response has header 'Content-Type'='application/json'
```

#### Testing a POST
```gherkin
Scenario: Perform a POST request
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
```gherkin
Scenario: Perform a PUT request

  Given a 'PUT' request
  Given the request has header 'Content-Type'='application/json'

  When the request is sent to '/resources'

  Then the server responds with status code '200'
  Then the response body matches '{"id":10, "name":"Rob","status":"active"}'
  Then the response has header 'Content-Type'='application/json'
```