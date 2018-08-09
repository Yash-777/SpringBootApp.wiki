#### Spring boot [read application properties](https://javadeveloperzone.com/spring-boot/spring-boot-read-application-properties/)

<kbd>application.properties</kbd> file contains all configuration properties of a spring boot application. `application.properties` also contains custom properties which might be useful for application.

application.properties file must be placed at root location of resource folder.

Spring boot provides multiple ways to read application.properties files:

 * Spring boot can read application properties file using <kbd>org.springframework.core.env.Environment</kbd>
 * Spring boot can also read application properties using <kbd>@ConfigurationProperties</kbd> annotation, here is an example to read application property using @ConfigurationProperties and another example can be found here.
 * Spring boot is also capable to read application properties using <kbd>@Bean</kbd> configuration
 * <kbd>@Value</kbd> annotation can also be used to read application.properties.

#### Spring boot @ConfigurationProperties, @PropertySource Example

Example <sup>[Reference Post](https://javadeveloperzone.com/spring-boot/spring-boot-read-properties-using-configurationproperties/)</sup>
```java
@Component // Declared as a component to allow @Autowired
@PropertySource("classpath:config.properties")
@ConfigurationProperties(prefix = "app") // prefix app, find app.* values
// If key available in applicaiton.properties it will read,if not available the search in config.properties.
public class AppPropertiesComponent {
	private String domain;	 // it will contains app.domain propery value
	private String subdomain;
	private int domainCount;
	// Setters, getters ...
}
```

**@PropertySource** has been available since _Spring 3.1_

_Spring 4_ and **@PropertySources** <sup>[Reference post](https://www.mkyong.com/spring/spring-propertysources-example/)</sup>
```java
@Configuration
@PropertySources({
  @PropertySource("classpath:config.properties"),
  @PropertySource("classpath:db.properties")
})
public class AppConfig {
  //...
}
```

Add Spring Boot configuration process in `POM.xml`

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-configuration-processor</artifactId>
	<optional>true</optional>
</dependency>
```

---

#### Spring Boot [Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/html/index.html)

 * [Common application properties](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html)

---