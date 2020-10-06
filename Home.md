# Cucumber HTTP steps 

This library aims to provide a bundle of Cucumber predefined steps to perform HTTP calls and perform verifications on the HTTP response.

There is a small test project demonstrating how to use this library here https://github.com/brobert83/cucumber_base_http_java8_springboot_test

## Steps provided
```java
@Given("^a '(.*)' request$")
@Given("^the request body is$")
@Given("^the request body is '(.*)'$")
@Given("^the request has header '(.*)'='(.*)'$")

@When("^the request is sent to '(.*)'$")

@Then("^the server responds with status code '(.*)'$")
@Then("^the response body matches$")
@Then("^the response body matches '(.*)'$")
@Then("^the response has header '(.*)'='(.*)'$")
```

## Contents
- [Setup](setup)
- [Examples](examples)
- [Interoperability](Interoperability)
- [Roadmap](roadmap)

# General considerations

- This main intention for this library is to be used in conjunction with Spring/Springboot
- The mechanism used to create interoperability is Spring beans wiring
- Currently only json response body is supported, anything else and the body assert will fail
