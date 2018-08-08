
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

The _**spring-boot-loader**_ modules lets Spring Boot support executable jar and war files. If you use the Maven plugin or the Gradle plugin, executable jars are automatically generated, and you generally do not need to know the details of how they work.

The org.springframework.boot.loader.Launcher class is a special bootstrap class that is used as an executable jar’s main entry point. It is the actual _`Main-Class`_ in your jar file, and it is used to setup an appropriate **URLClassLoader** and ultimately call your `main()` method.

**ExecutableArchiveLauncher** « There are three launcher subclasses ([JarLauncher](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-tools/spring-boot-loader/src/main/java/org/springframework/boot/loader/JarLauncher.java), [WarLauncher](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-tools/spring-boot-loader/src/main/java/org/springframework/boot/loader/WarLauncher.java), and PropertiesLauncher). Their purpose is to load resources (.class files and so on.) from nested jar files or war files in directories (as opposed to those explicitly on the classpath)._

> [Launcher Manifest](https://docs.spring.io/spring-boot/docs/current/reference/html/executable-jar.html#executable-jar-launcher-manifest) « You need to specify an appropriate Launcher as the `Main-Class` attribute of **`META-INF/MANIFEST.MF`**. The actual class that you want to launch (that is, the class that contains a main method) should be specified in the `Start-Class` attribute.

The following example shows a typical **`MANIFEST.MF`** for an executable **jar file**:
```mf
Main-Class: org.springframework.boot.loader.JarLauncher
Start-Class: com.mycompany.project.MyApplication
```
For a **war file**, it would be as follows:
```mf
Main-Class: org.springframework.boot.loader.WarLauncher
Start-Class: com.mycompany.project.MyApplication
```

> [Creating an executable jar](https://docs.spring.io/spring-boot/docs/1.2.5.RELEASE/reference/html/getting-started-first-application.html#getting-started-first-application-executable-jar) <sup>[maven-jar-plugin](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/pom.xml#L95)</sup>

Creates a BootJar task named bootJar that will create an executable, fat jar for the project. The jar will contain everything on the runtime classpath of the `main source set`; classes are packaged in `BOOT-INF/classes` and jars are packaged in `BOOT-INF/lib`.

The [`spring-boot-maven-plugin`](https://docs.spring.io/spring-boot/docs/current/maven-plugin/) can be used to create an executable “fat” JAR. If you use the [`spring-boot-starter-parent`](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/pom.xml#L95) POM, you can declare the plugin and your jars are repackaged as follows:

Executable [Jar File Structure](https://docs.spring.io/spring-boot/docs/current/reference/html/executable-jar.html#executable-jar-jar-file-structure):

```
example.jar
 |
 +-META-INF
 |  +-MANIFEST.MF
 +-org
 |  +-springframework
 |     +-boot
 |        +-loader
 |           +-<spring boot loader classes>
 +-BOOT-INF
    +-classes
    |  +-mycompany
    |     +-project
    |        +-YourClasses.class
    +-lib
       +-dependency1.jar
       +-dependency2.jar
```



> [Creating an executable war](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/#reacting-to-other-plugins-war) <sup>[maven-war-plugin](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/pom.xml#L107)</sup>

In addition to the standard packaging, everything in the providedRuntime configuration will be packaged in `WEB-INF/lib`-provided.

Executable [War File Structure](https://docs.spring.io/spring-boot/docs/current/reference/html/executable-jar.html#executable-jar-war-file-structure)

```
example.war
 |
 +-META-INF
 |  +-MANIFEST.MF
 +-org
 |  +-springframework
 |     +-boot
 |        +-loader
 |           +-<spring boot loader classes>
 +-WEB-INF
    +-classes
    |  +-com
    |     +-mycompany
    |        +-project
    |           +-YourClasses.class
    +-lib
    |  +-dependency1.jar
    |  +-dependency2.jar
    +-lib-provided
       +-servlet-api.jar
       +-dependency3.jar
```

> Create a [Non-executable JAR with Exclusions](https://docs.spring.io/spring-boot/docs/current/reference/html/howto-build.html#howto-create-a-nonexecutable-jar)

Often, if you have an executable and a non-executable jar as two separate build products, the executable version has additional configuration files that are not needed in a library jar. For example, the application.yml configuration file might by excluded from the non-executable JAR.

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin>
    <plugin>
      <artifactId>maven-jar-plugin</artifactId>
      <executions>
        <execution>
          <id>lib</id>
          <phase>package</phase>
          <goals>
            <goal>jar</goal>
          </goals>
          <configuration>
            <classifier>lib</classifier>
            <excludes>
              <exclude>application.yml</exclude>
            </excludes>
          </configuration>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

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

> **Eclipse / Window / Preferences / Java / Installed JRE's**
> (Check JRE is added to the newly created java porjects)
> [Maven ERROR] If you have set loaction to JRE, Use this in POM file `<java-version>1.8</java-version>` to avoid error.
> Or Add JDK rather than JRE.

> > [**Start-Class entry in its manifest.**](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/pom.xml#L95) `<start-class>com.github.boot.MainClass</start-class>`
>
> Failed to execute goal `org.springframework.boot:spring-boot-maven-plugin:1.5.4.RELEASE:run` (default-cli) on
>  project BootWeb: Execution default-cli of goal `org.springframework.boot:spring-boot-maven-plugin:1.5.4.RELEASE:run` failed: 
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

#### Reload Static Content using [**Developer Tools**](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-devtools.html)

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

#### [Reload Templates without Restarting the Container](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-reload-thymeleaf-template-content)
Most of the templating technologies supported by Spring Boot include a configuration option to disable caching (described later in this document). If you use the **spring-boot-devtools** module, these properties are automatically configured for you at development time.

#### Thymeleaf Templates
If you use Thymeleaf, set **`spring.thymeleaf.cache`** to `false`. See ThymeleafAutoConfiguration for other Thymeleaf customization options.

By default, Spring Boot’s Devtools module, `org.springframework.boot:spring-boot-devtools`, will be excluded from an executable `jar` or `war`. If you want to include Devtools in your archive set the [excludeDevtools property to `false`](https://docs.spring.io/spring-boot/docs/current/gradle-plugin/reference/html/#packaging-executable-configuring-excluding-devtools):

```groovy
bootWar {
    excludeDevtools = false
}
```