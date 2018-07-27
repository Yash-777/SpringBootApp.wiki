[Spring Boot][1] makes it very easy to create a Spring-powered application with a minimum amount of work. An application created with Spring Boot can be:

 - Created without a single line of XML configuration.
 - Created without any requirement of an application server because Spring Boot provides an application server (Embed Tomcat, Jetty or Undertow).
 - Largely autoconfigured with some sensible defaults and opinionated starter POMs to simplify your Maven configuration.
 - Provide production-ready features such as metrics, health checks, and externalized configuration.

Spring Boot consists of several (optional) modules

- [Spring Boot CLI][2]
- [Spring Boot Core][core]
- [Spring Boot Autoconfigure][3]
- [Spring Boot Actuator][4]
- [Spring Boot Starters][5]
- [Spring Boot Tools][6]

Spring Boot CLI
---------------
A command line interface, based on [Groovy](http://groovy-lang.org/), for starting/stopping Spring Boot created applications.<br />
By uisng CLI you can compile and run [Spring scripts are written in Groovy](https://spring.io/blog/2013/08/06/spring-boot-simplifying-spring-for-everyone#spring-scripts) by using the run command.

* [Running Applications with the CLI](https://docs.spring.io/spring-boot/docs/current/reference/html/cli-using-the-cli.html#cli-run): `hello.groovy`. 
    ```groovy
    @RestController
    class WebApplication {
        @RequestMapping("/")
        String home() {
            "Hello World!"
        }
    }
    ```
    To compile and run the application, type the following command:
    ```shell
    $ spring run hello.groovy
    ```

    _Groovy script is the main() method that calls `SpringApplication` and the `@EnableAutoConfiguration` annotation._
	<br />We automatically create the Spring `@Configuration` that you would otherwise need to write
	<br />We start up an embedded servlet container and handle incoming requests on port 8080
	
* Running Applications with the java: `hello.java`. 
    ```java
    @RestController
    @EnableAutoConfiguration
    class WebApplication {
        @RequestMapping("/")
        String home() {
            "Hello World!"
        }
        
        public static void main(String[] args) throws Exception {
            SpringApplication.run(WebApplication.class, args);
        }
    }
    ```
    To compile and run the application, type the following command:
    ```shell
    $ javac WebApplication.java
    $ java WebApplication
    ```

[SPRING INITIALIZR](http://start.spring.io/) <sub>bootstrap your application now</sub> <sup>[Example](https://medium.com/@hantsy/build-a-reactive-application-with-spring-boot-2-0-9e6ae64929d0)</sup>

![](https://cdn-images-1.medium.com/max/800/0*CGqvBOiwv4X9sLeO.png)

Spring Boot Core
----------------
The base for other modules, but it also provides some functionality that can be used on its own, eg. using command line arguments and YAML files as Spring `Environment` property sources and automatically binding environment properties to Spring bean properties (with validation).

Spring Boot Autoconfigure
-------------------------
Module to autoconfigure a wide range of Spring projects. It will detect the availability of certain frameworks (Spring Batch, Spring Data JPA, Hibernate, JDBC). When detected it will try to automatically configure that framework with some sensible defaults, which in general can be overridden in an `application.properties/.yml` file.

Spring based applications have a lot of configuration. When we use Spring MVC, we need to configure component scan, dispatcher servlet, a view resolver, web jars(for delivering static content) among other things. _Spring Boot comes with very little Spring configuration_

Spring Boot Actuator
--------------------
This project, when added, will enable certain enterprise features (Security, Metrics, Default Error pages) to your application. Like the auto configure module it uses autodetection to detect certain frameworks/features of your application.

Spring Boot Starters
--------------------
Different quickstart projects to include as a dependency in your Maven or Gradle build file. It will have the needed dependencies for that type of application. Currently, there are starter projects for a web project (Tomcat and Jetty based), Spring Batch, Spring Data JPA, Spring Integration, Spring Security exist. In the (near) future more may be expected.

Spring Boot Starters are just JAR Files. They are used by Spring Boot Framework to provide “Auto-Dependency Resolution”.


Spring Boot Tools
-----------------
The Maven and Gradle build tool, as well as the custom Spring Boot Loader (used in the single executable jar/war), is included in this project. 

[1]: https://github.com/spring-projects/spring-boot
[2]: https://github.com/spring-projects/spring-boot/tree/master/spring-boot-project/spring-boot-cli
[3]: https://github.com/spring-projects/spring-boot/tree/master/spring-boot-project/spring-boot-autoconfigure
[4]: https://github.com/spring-projects/spring-boot/tree/master/spring-boot-project/spring-boot-actuator
[5]: https://github.com/spring-projects/spring-boot/tree/master/spring-boot-project/spring-boot-starters
[6]:https://github.com/spring-projects/spring-boot/tree/master/spring-boot-project/spring-boot-tools
[core]: https://github.com/spring-projects/spring-boot

----

#### [Spring Boot Actuator](http://www.baeldung.com/spring-boot-actuators)

Spring Boot Actuator is a sub-project of Spring Boot. Which includes a number of additional features to help you Monitor and Mangae your application when it's pushed to production.

You can choose to Manage and Monitor your application using HTTP Endpoints, with JMX or even by Remote SHELL(SSH or TELNET). Auditing, Health and Metrics gathering can be automatically applied to your application.
