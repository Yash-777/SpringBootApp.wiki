#### Spring boot [read application properties](https://javadeveloperzone.com/spring-boot/spring-boot-read-application-properties/)

<kbd>application.properties</kbd> file contains all configuration properties of a spring boot application. `application.properties` also contains custom properties which might be useful for application.

application.properties file must be placed at root location of resource folder.

Spring boot provides multiple ways to read application.properties files:

 * Spring boot can read application properties file using <kbd>org.springframework.core.env.Environment</kbd>
 * Spring boot can also read application properties using <kbd>@ConfigurationProperties</kbd> annotation, here is an example to read application property using @ConfigurationProperties and another example can be found here.
 * Spring boot is also capable to read application properties using <kbd>@Bean</kbd> configuration
 * <kbd>@Value</kbd> annotation can also be used to read application.properties. @Value has been available since Spring 3.0


#### Using Spring @Value with Defaults <sup>[baeldung.com](https://www.baeldung.com/spring-value-defaults), [mkyong.com](https://www.mkyong.com/spring3/spring-value-default-value/)</sup>

Spring’s @Value annotation provides a convenient way to inject property values into components. It’s also quite useful to provide sensible defaults for cases where a property may not be present.

That’s what we’re going to be focusing on in this article – how to specify a default value for the @Value Spring annotation. For a more detailed quick guide on @Value, see the article [here](https://www.baeldung.com/spring-value-annotation).

Let’s look at the basic syntax for setting a default value for a property:
```java
@Value("${some.key:my default value}")
private String stringWithDefaultValue;

@Value("${some.key:true}")
private boolean booleanWithDefaultValue;

@Value("${some.key:42}")
private int intWithDefaultValue;

@Value("${my.int.config: 100}")
int myIntConfig;
```
> Note: there is no space before the colon, but an extra space after the colon.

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
@Component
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

##### @Component

Indicates that an annotated class is a "component". Such classes are considered as candidates for auto-detection when using annotation-based configuration and classpath scanning. 

Other class-level annotations may be considered as identifying a component as well, typically a special kind of component: e.g. the @Repository annotation or AspectJ's @Aspect annotation. 

```java
@Component
@PropertySources({
	@PropertySource(value = "classpath:global.properties", ignoreResourceNotFound=true),
	@PropertySource("classpath:config.properties")
})
@ConfigurationProperties(prefix = "app") // prefix app, find app.* values
// If key available in applicaiton.properties it will read,if not available the search in global.properties.
public class AppPropertiesComponent {
	private String domain;	 // it will contains app.domain propery value
	private String subdomain;
	private int domainCount;
	// Setters and getters.
}
```

##### @Configuration

Indicates that a class declares one or more @Bean methods and may be processed by the Spring container to generate bean definitions and service requests for those beans at runtime, for example: 

```java
@Configuration
public class TomcatHttpAndHttpsConfig {
	
	@Value("${app.ssl.redirect:true}")
	private boolean sslRedirect;
	
	@Value("${app.domain}")
	private String applicationDomain;
	
	@PostConstruct
	public void print() {
		System.out.println("============");
		System.out.println("Application Domain Name : "+ applicationDomain);
		System.out.println("SSL Redirect            : "+ sslRedirect);
		System.out.println("============");
	}
}
```

---

#### Spring Boot [Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/html/index.html)

 * [Common application properties](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html)

---