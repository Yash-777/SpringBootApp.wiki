#### application-servlet.xml (vs) application.properties

```xml
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver" p:prefix="/WEB-INF/jsp/" p:suffix=".jsp" />
```
```properties
spring.mvc.view.prefix= /WEB-INF/pages/
spring.mvc.view.suffix= .jsp
```

---

Activates various annotations to be detected in bean classes: Spring's `@Required,@Resource,@Inject and @Autowired`

Scans the class-path for annotated components that will be auto-registered as Spring beans. For example `@Controller,@Repository,@Component and @Service`. Make sure to set the correct base-package
```xml
<context:annotation-config/>
<context:component-scan base-package="com.github.controllers,com.github.service,com.github.dto,com.github.dao" />
```
```java
@SpringBootApplication(scanBasePackages = {"com.github.yash777.*"})
//(OR)
@ComponentScan(value = {"com.github.yash777"})
@ComponentScan({"com.github.controllers","com.github.service", "com.github.dto"})
```

---

#### MVC [Static Content](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-web-applications.html#boot-features-spring-mvc-static-content)


In Spring every request will go through the DispatcherServlet. To avoid Static file request through DispatcherServlet(Front contoller) we configure MVC Static content.

URL: `localhost:8080/Project/staticFiles/path/file.js` « static resources in the _**`${webappRoot}/resources`**_ directory.
```xml
<mvc:annotation-driven />
  <mvc:resources mapping="/staticFiles/path/**" location="/staticFilesFolder/js/" cache-period="60"/>

  <mvc:resources mapping="/css/**" location="/resources/css/"/>
  <mvc:resources mapping="/img/**" location="/resources/img/"/>
  <mvc:resources mapping="/js/**" location="/resources/js/"/>
```
URL: `http://localhost:8090/resources/static/StaticView.html`
```properties
spring.mvc.static-path-pattern=/resources/static/**
```

#### [The ResourceHttpRequestHandler](https://www.baeldung.com/spring-mvc-static-resources)
Spring 3.1. introduced the ResourceHandlerRegistry to configure ResourceHttpRequestHandlers for serving static resources from the classpath, the WAR, or the file system. We can configure the ResourceHandlerRegistry programmatically inside our web context configuration class.

Serving a Resource Stored in the WAR « Files located in the WAR’s _**webapp/resources**_ folder.
```java
@Configuration
@EnableWebMvc
public class MvcConfig implements WebMvcConfigurer {
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry
          .addResourceHandler("/resources/**")
          .addResourceLocations("/resources/"); 
    }
}
```
Now that we have added the **/js/**** pattern to the ResourceHandler, lets include the foo.js resource located in the _**webapp/js/**_ directory
```java
registry
	.addResourceHandler("/css/**")
	.addResourceLocations("/css/")
	.setCachePeriod(3600)
	.resourceChain(true)
	.addResolver(new GzipResourceResolver())
	.addResolver(new PathResourceResolver());
```
You can access from URL:`http://localhost:8090/css/style.css`.