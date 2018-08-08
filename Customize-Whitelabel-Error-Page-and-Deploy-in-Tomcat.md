#### Customize Whitelabel Error Page

 * [baeldung.com](http://www.baeldung.com/spring-boot-custom-error-page)
 * [logicbig.com](https://www.logicbig.com/tutorials/spring-framework/spring-boot/disable-default-error-page.html)
 * Image form [toptal.io](https://www.toptal.com/java/spring-boot-rest-api-error-handling)

   <img src="https://uploads.toptal.io/blog/image/123907/toptal-blog-image-1503383072401-63f695772c7da29bae73732818252d7d.png" height="200" >

---

#### Disabling whitelabel
Method 1: Using 'server.error.whitelabel.enabled=false' in `/src/main/resources/application.properties` file.

```properties
spring.mvc.view.prefix= /WEB-INF/pages/
spring.mvc.view.suffix= .jsp
server.error.whitelabel.enabled=false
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