# Base for Cucumber HTTP steps [![Build Status](https://travis-ci.com/brobert83/cucumber_base_http_java8.svg?branch=master)](https://travis-ci.com/brobert83/cucumber_base_http_java8)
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