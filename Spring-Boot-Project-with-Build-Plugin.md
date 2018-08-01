
A typical Spring Boot project will apply the `groovy`, `java, or org.jetbrains.kotlin.jvm` plugin and the `io.spring.dependency-management` plugin as a minimum.

----

**Spring Boot Tools** « The Maven and Gradle build tool, as well as the custom Spring Boot Loader (used in the single executable jar/war), is included in this project.

#### Spring Boot Build Plugins

Use any one from these plugins to package executable jar or war archives, run Spring Boot applications, and use the dependency management provided by spring-boot-dependencies.
<br /> _These plugin's are used to create executable archives (jar files and war files) that contain all of an application’s dependencies and can then be run with **java -jar**._

 * [Gradle Plugin](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/)
 * [Maven Plugin](https://docs.spring.io/spring-boot/docs/current/maven-plugin/)

The goal of Spring Boot is to provide a set of tools for quickly building Spring applications that are easy to configure.

The Spring Boot Plugin has the following goals.

 * _**spring-boot:run**_ runs your Spring Boot application.
 * _**spring-boot:repackage**_ repackages your jar/war to be executable.
 * _**spring-boot:start**_ and _**spring-boot:stop**_ to manage the lifecycle of your Spring Boot application (i.e. for integration tests).
 * _**spring-boot:build-info**_ generates build information that can be used by the Actuator.

_By default, the run goal runs in the same process unless jvm arguments or an agent have been specified._

---

Executable JAR/WAR [POM form boot-parent](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/pom.xml#L95) with main method.

> In addition to the standard packaging, everything in the providedRuntime configuration will be packaged in WEB-INF/lib-provided.

 * [Creating an executable jar](https://docs.spring.io/spring-boot/docs/1.2.5.RELEASE/reference/html/getting-started-first-application.html#getting-started-first-application-executable-jar)
 * []()
 
----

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
> > `<java-version>1.8</java-version>`
>
> [ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.1:compile (default-compile) on project BootWeb: Compilation failure
> [ERROR] No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?

> Eclipse / Window / Preferences / Java / Installed JRE's
> (Check JRE is added to the newly created java porjects)
> [Maven ERROR] If you have set loaction to JRE, Use this in POM file `<java-version>1.8</java-version>` to avoid error.
> Or Add JDK rather than JRE.

> > [**Start-Class entry in its manifest.**](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/pom.xml#L95) `<start-class>com.github.boot.MainClass</start-class>`
>
> Failed to execute goal org.springframework.boot:spring-boot-maven-plugin:1.5.4.RELEASE:run (default-cli) on
>  project BootWeb: Execution default-cli of goal org.springframework.boot:spring-boot-maven-plugin:1.5.4.RELEASE:run failed: 
>  Unable to find a single main class from the following candidates 
>  [com.github.boot.MainClass, com.github.boot.MainClass2]

#### [Running Your Application](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-running-your-application.html)

 * _**Running from an IDE**_ « You can run a Spring Boot application from your IDE as a simple Java application
 * _**Running as a Packaged Application**_ « If you use the Spring Boot Maven or Gradle plugins to create an executable jar, you can run your application using `java -jar`, as shown in the following example:
    ```shell
    $ java -jar target/myapplication-0.0.1-SNAPSHOT.jar
    ```
 * _**Using the Maven Plugin**_ « The Spring Boot Maven plugin includes a run goal that can be used to quickly compile and `run` your application.
    ```cmd
    $ mvn spring-boot:run
    ```
 * _**Using the Gradle Plugin**_ « The Spring Boot Gradle plugin also includes a `bootRun` task that can be used to run your application in an exploded form.
    ```cmd
    $ gradle bootRun
    ```
----

Developing your first Spring Boot application [`docs.spring.io`](https://docs.spring.io/spring-boot/docs/1.2.5.RELEASE/reference/html/getting-started-first-application.html)
<br />
Building an Application with Spring Boot [`spring.io`](https://spring.io/guides/gs/spring-boot/)
<br />


---

#### Spring Boot Maven Plugin
The Spring Boot Maven Plugin provides Spring Boot support in Maven, allowing you to package executable jar or war archives and run an application “in-place”.

* [**Developer Tools**](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-devtools.html)

_Developer tools are automatically disabled when running a fully packaged application. If you want to use a certain remote devtools feature, you need to disable the excludeDevtools build property to include it. The property is supported with both the Maven and Gradle plugins._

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
When devtools is running, it detects change when you recompile your application and automatically refreshes it. This works for not only resources but code as well. It also provides a **LiveReload server** so that it can automatically trigger a browser refresh whenever things change.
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