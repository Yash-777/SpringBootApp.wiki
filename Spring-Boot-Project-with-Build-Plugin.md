
A typical Spring Boot project will apply the `groovy`, `java, or org.jetbrains.kotlin.jvm` plugin and the `io.spring.dependency-management` plugin as a minimum.

----

**Spring Boot Tools** « The Maven and Gradle build tool, as well as the custom Spring Boot Loader (used in the single executable jar/war), is included in this project.

#### Spring Boot Build Plugins

Use any one from these plugins to package executable jar or war archives, run Spring Boot applications, and use the dependency management provided by spring-boot-dependencies.
<br /> _These plugin's are used to create executable archives (jar files and war files) that contain all of an application’s dependencies and can then be run with **java -jar**._

 * [Gradle Plugin](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/)
 * [Maven Plugin](https://docs.spring.io/spring-boot/docs/current/maven-plugin/)

The goal of Spring Boot is to provide a set of tools for quickly building Spring applications that are easy to configure.

> **By default, the executable archive’s main class will be [configured automatically](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/#packaging-executable-configuring) by looking for a class with a `public static void main(String[])` method in directories on the task’s classpath.**

```groovy
springBoot {
	mainClassName = 'com.example.ExampleApplication'
}
```

[_**Boot application with multiple main methods**_](https://stackoverflow.com/a/23217203/5081877)

```xml
<properties>
    <!-- The main class to start by executing java -jar -->
    <start-class>com.mycorp.starter.HelloWorldApplication</start-class>
</properties>

<!-- OR -->

<build>
<plugins>
    <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
        <configuration>
            <mainClass>myPackage.HelloWorld</mainClass> 
        </configuration>
    </plugin>
    <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
            <fork>true</fork>
            <executable>D:\jdk1.8\bin\javaw.exe</executable>
        </configuration>
    </plugin>
</plugins>

```


----

Developing your first Spring Boot application [`docs.spring.io`](https://docs.spring.io/spring-boot/docs/1.2.5.RELEASE/reference/html/getting-started-first-application.html)
<br />
Building an Application with Spring Boot [`spring.io`](https://spring.io/guides/gs/spring-boot/)
<br />


---

#### Spring Boot Maven Plugin
The Spring Boot Maven Plugin provides Spring Boot support in Maven, allowing you to package executable jar or war archives and run an application “in-place”.

* **Include DevTools**

Spring Boot 1.3 has introduced devtools, a module to improve the development-time experience when working on Spring Boot applications. To enable it, just add the following dependency to your project:
```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <version>2.0.4.RELEASE</version>
    <optional>true</optional>
  </dependency>
</dependencies>
```
When devtools is running, it detects change when you recompile your application and automatically refreshes it. This works for not only resources but code as well. It also provides a LiveReload server so that it can automatically trigger a browser refresh whenever things change.
<br />
Devtools can also be configured to only refresh the browser whenever a static resource has changed (and ignore any change in the code). Just include the following property in your project:
```
spring.devtools.remote.restart.enabled=false
```

By default, Spring Boot’s Devtools module, `org.springframework.boot:spring-boot-devtools`, will be excluded from an executable `jar` or `war`. If you want to include Devtools in your archive set the [excludeDevtools property to `false`](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/#packaging-executable-configuring-excluding-devtools):

```groovy
bootWar {
	excludeDevtools = false
}
```