#### Spring boot [read application properties](https://javadeveloperzone.com/spring-boot/spring-boot-read-application-properties/)

<kbd>application.properties</kbd> file contains all configuration properties of a spring boot application. `application.properties` also contains custom properties which might be useful for application.

application.properties file must be placed at root location of resource folder.

Spring boot provides multiple ways to read application.properties files:

 * Spring boot can read application properties file using <kbd>org.springframework.core.env.Environment</kbd>
 * Spring boot can also read application properties using <kbd>@ConfigurationProperties</kbd> annotation, here is an example to read application property using @ConfigurationProperties and another example can be found here.
 * Spring boot is also capable to read application properties using <kbd>@Bean</kbd> configuration
 * <kbd>@Value</kbd> annotation can also be used to read application.properties.

---

#### Spring Boot [Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/html/index.html)

 * [Common application properties](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html)

---