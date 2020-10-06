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