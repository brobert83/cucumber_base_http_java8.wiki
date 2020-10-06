# Customize the ObjectMapper and baseUrl

The code below shows:
- how to tell the library what the base part of the url used to make the calls is
- how the ObjectMapper used to perform assertions can be changed

```java
@ActiveProfiles("cucumber")
@CucumberContextConfiguration
@SpringBootTest(
        webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT,
        classes = {
                StepsBase.SpringTestConfig.class, // the class just below
                CucumberBaseSpringConfig.class, // library class, required
                MySpringBootApp.class, // your @SpringBootApplication class
                MySpringApplicationConfiguration.class // a class annotated with @Configuration
        }
)
public class StepsBase {

    @Lazy // lazy is needed because @LocalServerPort is not available at context creation time, take a little while for the servlet container to be up
    @Profile("cucumber")
    @Configuration
    public static class SpringTestConfig {

        // ==== Customize the ObjectMapper used to perform body json comparisons ====
        // this defaults to new ObjectMapper if not declared
        @Bean
        Supplier<ObjectMapper> objectMapperSupplier(ObjectMapper objectMapper) {
            return () -> objectMapper;
        }
        
        // ==== Customize how the url is constructed (the base part) ====
        // this defaults to "http://localhost:8080" if not declared 
        @Bean
        Supplier<String> baseUrl(@LocalServerPort int port) {
            return () -> "http://localhost:" + port;
        }

    }

}
```

# Access the *cucumberHttpContext* bean 

This bean is used to pass state in between steps.

In case you want to perform additional assertions on the http response or tune the request, you can inject the CucumberHttpContext bean in your step definition class

For example:
```java
public class MySteps {
    
    @Autowired CucumberHttpContext cucumberHttpContext;

    @Given("^some custom setup$")
    public void someSetup(){
        //..
        cucumberHttpContext.getRequestHeaders().put("john","smith");
        //...
    }

    @Given("^some custom check$")
    public void someCheck(){
        //..
        assertThat(cucumberHttpContext.getHttpResponse().getBody()).contains("apples");
        //...
    }
}
```

# Alter how the http call is performed

The *unirestHttpHandlers* bean holds the request handlers.

In case you want to change how the http call is made for a particular method type, inject the *unirestHttpHandlers* bean and replace the entries you want.

A way of doing that (a little hacky) is to declare a dummy bean in your spring config, inject it via parameter, and modify it there.

_Note_: The underlying library used to make the calls is Unirest and the current implementation does not allow for generic response types, so you will need to use it.

Like so: 
```java
    
    @Configuration
    public static class SpringTestConfig {

        @Bean
        boolean customPostHandler(Map<String, HttpRequestHandler<HttpResponse<String>>> unirestHttpHandlers){

            unirestHttpHandlers.put("post", context -> {
                
                // do your customization here
                return null;
            });

            return true;
        }
}
```