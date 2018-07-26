
#### [`Spring Boot`](https://spring.io/projects/spring-boot) – [_Simplifying Spring for Everyone_](https://spring.io/blog/2013/08/06/spring-boot-simplifying-spring-for-everyone)

<img src="http://blog.springsource.org/wp-content/uploads/2013/08/spring.png" alt="Spring Boot in Context" style="margin-left:60px">

> Spring Boot does not generate code and there is absolutely no requirement for XML configuration.

---

#### [Building an Application with Spring Boot](https://spring.io/guides/gs/spring-boot/)


---

#### COMMON SPRING BOOT PROPERTIES « [`application.properties`](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html)

Various properties can be specified inside your application.properties file, inside your application.yml file, or as command line switches.

```
# Preferred JSON mapper to use for HTTP message conversion to use Gson instead of Jackson.
spring.http.converters.preferred-json-mapper=gson

# JACKSON on/off features that affect the way Java objects are serialized.
spring.jackson.serialization.write-dates-as-timestamps=false
```