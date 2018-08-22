**Bean:** is an object, which is created, managed and destroyed in Spring Container. We can inject an object into the Spring Container through the metadata(either xml or annotation), which is called inversion of control.

From Stack [Post](https://stackoverflow.com/a/49443630/5081877)

| Bean | Bean Life Cycle |
| :--: | :--: |
| ![](https://i.stack.imgur.com/UugO2.jpg) | ![](https://i.stack.imgur.com/kpxyA.jpg) |


---

**[@Bean](https://docs.spring.io/spring-javaconfig/docs/1.0.0.M4/reference/html/ch02s02.html) is a method-level annotation** and a direct analog of the XML <bean/> element. The annotation supports most of the attributes offered by <bean/>, such as: init-method, destroy-method, autowiring, lazy-init, dependency-check, depends-on and scope.

#### Declaring a bean
To declare a bean, simply annotate a method with the @Bean annotation. When JavaConfig encounters such a method, it will execute that method and register the return value as a bean within a BeanFactory. By default, the bean name will be the same as the method name (see bean naming for details on how to customize this behavior). The following is a simple example of a @Bean method declaration:
```java
@Configuration
public class AppConfig {
    @Bean
    public TransferService transferService() {
        return new TransferServiceImpl();
    }
}
```
For comparison sake, the configuration above is exactly equivalent to the following Spring XML:
```xml
<beans>
    <bean name="transferService" class="com.acme.TransferServiceImpl"/>
</beans>
```
             
#### Bean Names

While a name attribute is available, the default strategy fordetermining the name of a bean is to use the name of the @Bean method.This is convenient and intuitive, but if explicit naming is desired, the name attribute (or its alias value) may be used. Also notethat name accepts an array of Strings, allowing for multiple names(i.e. a primary bean name plus one or more aliases) for a single bean.
```java
     @Bean({"b1", "b2"}) // bean available as 'b1' and 'b2', but not 'myBean'
     public MyBean myBean() {
         // instantiate and configure MyBean obj
         return obj;
     }
```


#### @Bean Methods in @Configuration Classes

Typically, **@Bean methods are declared within `@Configuration` classes**. In this case, bean methods may reference other @Bean methods in thesame class by calling them directly. This ensures that references between beansare strongly typed and navigable. Such so-called 'inter-bean references' areguaranteed to respect scoping and AOP semantics, just like getBean() lookupswould. These are the semantics known from the original **'Spring JavaConfig'** projectwhich require CGLIB subclassing of each such configuration class at runtime. As aconsequence, @Configuration classes and their factory methods must not bemarked as final or private in this mode. For example: 
```java
 @Configuration
 public class AppConfig {

     @Bean
     public FooService fooService() {
         return new FooService(fooRepository());
     }

     @Bean
     public FooRepository fooRepository() {
         return new JdbcFooRepository(dataSource());
     }

     // ...
 }
```

#### @Bean Lite Mode

**@Bean methods may also be declared within classes that are not-annotated with @Configuration.** For example, bean methods may be declaredin a @Component class or even in a plain old class. In such cases,a @Bean method will get processed in a so-called 'lite' mode. 

Bean methods in lite mode will be treated as plain factorymethods by the container (similar to factory-method declarationsin XML), with scoping and lifecycle callbacks properly applied. The containingclass remains unmodified in this case, and there are no unusual constraints forthe containing class or the factory methods. 

In contrast to the semantics for bean methods in @Configuration classes, 'inter-bean references' are not supported in lite mode. Instead,when one @Bean-method invokes another @Bean-method in litemode, the invocation is a standard Java method invocation; Spring does not interceptthe invocation via a CGLIB proxy. This is analogous to inter-@Transactionalmethod calls where in proxy mode, Spring does not intercept the invocation — Spring does so only in AspectJ mode. 

For example:
```java
 @Component
 public class Calculator {
     public int sum(int a, int b) {
         return a+b;
     }

     @Bean
     public MyBean myBean() {
         return new MyBean();
     }
 }
```

----

#### BeanFactoryPostProcessor-returning @Bean methods

Special consideration must be taken for @Bean methods that return Spring BeanFactoryPostProcessor(BFPP) types. Because BFPP objects must be instantiated very early in thecontainer lifecycle, they can interfere with processing of annotations such as **@Autowired**, **@Value**, and **@PostConstruct** within @Configuration classes. To avoid theselifecycle issues, mark BFPP-returning @Bean methods as static. For example:
```java
     @Bean
     public static PropertySourcesPlaceholderConfigurer pspc() {
         // instantiate, configure and return pspc ...
     }
```

Example: [@Value, @PostConstruct Properties](https://stackoverflow.com/a/40686527/5081877)

```java
@Configuration
public class TomcatHttpAndHttpsConfig {
    
    
    @Value("${app.http.port:8080}")
    private int httpPort;
    @Value("${app.https.port:8443}")
    private int httpsPort;
    
    @Value("${app.ssl.redirect:false}")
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
    
    @Bean
    public ServletWebServerFactory servletContainer(){
        // embedded.tomcat.TomcatWebServer «  Tomcat started on port(s): 8443 (https) 8080 (http) with context path ''
        if( sslRedirect ) {
            return this.tomcatRedirectHttpToHttpsConfig();
        } else {
            return this.tomcatHttpToHttpsConfig();
        }
    }

    /* 
    * https://localhost:8443/ - Response status 200
    * http://localhost:8080/  - Response status 200
    */
    private TomcatServletWebServerFactory tomcatHttpToHttpsConfig() {
        TomcatServletWebServerFactory tomcat = new TomcatServletWebServerFactory();
        tomcat.addAdditionalTomcatConnectors(initiateHttpConnector());
        return tomcat;
    }
    
    /* 
    * IN-Request 8080 - Redirect Request with status code 302 - In-Request 8443
    * https://localhost:8443/ - Response status 200
    * http://localhost:8080/  - Response status 302 - [ReDirect request with 8443] - status 200 
    */
    private TomcatServletWebServerFactory tomcatRedirectHttpToHttpsConfig() {
        TomcatServletWebServerFactory tomcat = new TomcatServletWebServerFactory() {
            @Override
            protected void postProcessContext(Context context) {
                SecurityConstraint securityConstraint = new SecurityConstraint();
                securityConstraint.setUserConstraint("CONFIDENTIAL");
                SecurityCollection collection = new SecurityCollection();
                collection.addPattern("/*");
                securityConstraint.addCollection(collection);
                context.addConstraint(securityConstraint);
            }
        };
        tomcat.addAdditionalTomcatConnectors(redirectConnector());
        
        return tomcat;
    }
    
    private Connector initiateHttpConnector(){
        Connector connector = new Connector(TomcatServletWebServerFactory.DEFAULT_PROTOCOL);
        connector.setScheme("http");
        connector.setPort( this.httpPort );
        connector.setSecure(false);
        return connector;
    }
    
    private Connector redirectConnector(){
        Connector connector = new Connector(TomcatServletWebServerFactory.DEFAULT_PROTOCOL);
        connector.setScheme("http");
        connector.setPort( this.httpPort );
        connector.setSecure(false);
        connector.setRedirectPort( this.httpsPort );
        return connector;
    }
}
```
