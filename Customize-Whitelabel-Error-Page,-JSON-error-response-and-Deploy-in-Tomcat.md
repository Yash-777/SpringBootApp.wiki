#### [Template Engines](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-spring-mvc-template-engines)
As well as REST web services, you can also use Spring MVC to serve dynamic HTML content. Spring MVC supports a variety of templating technologies, including Thymeleaf, FreeMarker, and JSPs. Also, many other templating engines include their own Spring MVC integrations.

Spring Boot includes auto-configuration support for the following templating engines:

 * FreeMarker
 * Groovy
 * Thymeleaf
 * Mustache

> If possible, JSPs should be avoided. There are several known limitations when using them with embedded servlet containers. <sup>[To use JSP](https://stackoverflow.com/q/38777723/5081877)</sup>

When you use one of these templating engines with the default configuration, your templates are picked up automatically from <kbd>**src/main/resources/templates**</kbd>.

#### Customize the [‘whitelabel’ Error Page](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-customize-the-whitelabel-error-page)

Spring Boot installs a ‘whitelabel’ error page that you see in a browser client if you encounter a server error (machine clients consuming JSON and other media types should see a sensible response with the right error code).

> Set **`server.error.whitelabel.enabled=false`** to switch the default error page off. Doing so restores the default of the servlet container that you are using. Note that Spring Boot still tries to resolve the error view, so you should probably add your own error page rather than disabling it completely.

Overriding the error page with your own depends on the templating technology that you use. For example, if you use **Thymeleaf**, you can add an error.html template. If you use FreeMarker, you can add an error.ftl template. In general, you need a View that resolves with a name of error or a @Controller that handles the /error path. Unless you replaced some of the default configuration, you should find a BeanNameViewResolver in your ApplicationContext, so a @Bean named error would be a simple way of doing that. See [ErrorMvcAutoConfiguration](https://github.com/spring-projects/spring-boot/blob/v2.0.4.RELEASE/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/web/servlet/error/ErrorMvcAutoConfiguration.java) for more options.

See also the section on `“Error Handling”` for details of how to register handlers in the servlet container.

For example, to map 404 to a static HTML file, your folder structure would be as follows:
```
src/
 +- main/
     +- java/
     |   + <source code>
     +- resources/
         +- public/
             +- error/
             |   +- 404.html
             +- <other public assets>
```

#### [Reload Templates without Restarting the Container](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-reload-thymeleaf-template-content)
Most of the templating technologies supported by Spring Boot include a configuration option to disable caching (described later in this document). If you use the **spring-boot-devtools** module, these properties are automatically configured for you at development time.

#### Thymeleaf Templates
If you use Thymeleaf, set **`spring.thymeleaf.cache`** to `false`. See ThymeleafAutoConfiguration for other Thymeleaf customization options.

#### Disabling whitelabel
Method 1: Using 'server.error.whitelabel.enabled=false' in `/src/main/resources/application.properties` file.

```properties
spring.mvc.view.prefix= /WEB-INF/pages/
spring.mvc.view.suffix= .jsp
server.error.whitelabel.enabled=false
```

---

#### Custom Error Message Handling for REST API

 * [Stack Post](https://stackoverflow.com/a/47918918/5081877)
 * [springboottutorial](http://www.springboottutorial.com/spring-boot-exception-handling-for-rest-services)
 * [baeldung](https://www.baeldung.com/global-error-handler-in-a-spring-rest-api)


Create a custom exception.

```java
public class JDBCEntityNotFoundException extends Exception {

    private static final long serialVersionUID = 992971926160511772L;

    public JDBCEntityNotFoundException() {
        super();
    }
    public JDBCEntityNotFoundException(String message, Throwable cause) {
        super(message, cause);
    }
    public JDBCEntityNotFoundException(Throwable cause) {
        super(cause);
    }
    
    private int errorCode;
    private String errorMessage;
    public JDBCEntityNotFoundException(String message) {
        super(message);
        this.errorMessage = message;
    }
    public JDBCEntityNotFoundException(String message, int errorCode) {
        super();
        this.errorCode = errorCode;
        this.errorMessage = message;
    }


    public void setErrorCode(int errorCode) {
        this.errorCode = errorCode;
    }
    public int getErrorCode() {
        return errorCode;
    }

    public void setErrorMessage(String errorMessage) {
        this.errorMessage = errorMessage;
    }
    public String getErrorMessage() {
        return errorMessage;
    }
}
```
Create a custom response entity.

```java
public class RestException_ResponseDetails {
    private Date timestamp;
    private String message;
    private String details;
    
    public RestException_ResponseDetails() {
    }
    
    public RestException_ResponseDetails(String error) {
        this.message = error;
    }
    
    public RestException_ResponseDetails(Date timestamp, String message, String details) {
        super();
        this.timestamp = timestamp;
        this.message = message;
        this.details = details;
    }

    public Date getTimestamp() {
        return timestamp;
    }
    public void setTimestamp(Date timestamp) {
        this.timestamp = timestamp;
    }

    public String getMessage() {
        return message;
    }
    public void setMessage(String message) {
        this.message = message;
    }

    public String getDetails() {
        return details;
    }
    public void setDetails(String details) {
        this.details = details;
    }
}
```

Create a ControllerAdvice with ExceptionHandler for custom exception, it will handle the custom exception, populate and return the custom response as below.

```java
@Order(Ordered.HIGHEST_PRECEDENCE)
@ControllerAdvice
public class RestCustomizedExceptionHandler extends ResponseEntityExceptionHandler {
    
    @ExceptionHandler(JDBCEntityNotFoundException.class)
    //@ResponseStatus(HttpStatus.BAD_REQUEST)
    @ResponseBody
    public Object processValidationError(JDBCEntityNotFoundException ex, WebRequest request) {
        RestException_ResponseDetails response =
            new RestException_ResponseDetails(new Date(), ex.getMessage(), request.getDescription(false));
        return response;
    }
    
    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<RestException_ResponseDetails> handleRuntimeException(RuntimeException ex, WebRequest request) {
        RestException_ResponseDetails errorDetails = 
            new RestException_ResponseDetails(new Date(), ex.getMessage(), request.getDescription(false));
        return new ResponseEntity<>(errorDetails, HttpStatus.NOT_FOUND);
    }

}
```

URL's with the json response.
```
http://localhost:8090/students/findById/5
{
"timestamp":"2018-08-08T13:07:35.044+0000",
"message":"Data not available for the requested id.",
"details":"uri=/students/findById/5"
}

http://localhost:8090/exception
{
"timestamp":"2018-08-08T13:06:06.153+0000",
"message":"test exception",
"details":"uri=/exception"
}
```

---

Deploy the war to embedded container

```
mvn spring-boot-run
```

Run the locally installed tomcat server and deploy the war as [**Manager web application**](https://github.com/Yash-777/SteamingServlet/wiki/Tomcat-container-managed-security)

```xml
 <build>
  <finalName>whitelabel-example</finalName>
  <plugins>
   <plugin>
    <groupId>org.apache.tomcat.maven</groupId>
    <artifactId>tomcat7-maven-plugin</artifactId>
    <version>2.2</version>
    <configuration>
     <url>http://localhost:8080/manager/text</url>
     <username>YashTomcatAdmin</username>
     <password>TomcatReleamPassword</password>
    </configuration>
   </plugin>
  </plugins>
 </build>
```
Run command
```
mvn clean tomcat7:deploy
```

---

 * [baeldung.com](http://www.baeldung.com/spring-boot-custom-error-page)
 * [logicbig.com](https://www.logicbig.com/tutorials/spring-framework/spring-boot/disable-default-error-page.html)

#### Spring Boot REST API Error Handling <sup>[toptal.io](https://www.toptal.com/java/spring-boot-rest-api-error-handling)</sup>

| Exception is thrown by Service | Handling Exceptions |
| :--: | :--: |
| <img src="https://uploads.toptal.io/blog/image/123907/toptal-blog-image-1503383072401-63f695772c7da29bae73732818252d7d.png" height="300" > | <img src="https://uploads.toptal.io/blog/image/123908/toptal-blog-image-1503383110049-1cd3d10e7706d202ceb2a844d63f7351.png" height="300"> |

