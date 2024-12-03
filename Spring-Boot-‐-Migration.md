> [XML Formatter](https://www.freeformatter.com/xml-formatter.html#before-output), [textcompare xml](https://www.textcompare.org/xml/)

#### [Spring Boot Starter Parent](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-parent) 

Java Version Compatibility:

 * Spring Boot 2.6.x supports Java 8, 11, and 17.
 * Spring Boot 3.2.0 requires a minimum of Java 17.

> [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)<sup>[baeldung.com](https://www.baeldung.com/spring-boot-3-migration)</sup>: Before you start the upgrade, make sure to upgrade to the latest available 2.7.x version. Spring Boot 3.0 marks a major milestone for the framework, bringing several important modifications to its core components.

| Dependency | Spring Boot 2.6.6<sup>[dependencies](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.6.6/spring-boot-dependencies-2.6.6.pom)</sup> | Spring Boot 2.7.18<sup>[dependencies](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.7.18/spring-boot-dependencies-2.7.18.pom)</sup> | Spring Boot 3.2.0<sup>[dependencies](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/3.2.0/spring-boot-dependencies-3.2.0.pom)</sup> |
| :-- | -- | -- | -- |
| Spring Framework<br/>spring-framework.version | 5.3.18 | 5.3.31<br/>[spring-framework-bom-5.3.31](https://repo1.maven.org/maven2/org/springframework/spring-framework-bom/5.3.31/spring-framework-bom-5.3.31.pom)<br/> » org.springframework:spring-jdbc<br/> » org.springframework:spring-tx | 6.1.1 |
| Spring Data JPA<br/><br/>Hibernate » org.hibernate | spring-data-jpa:2.6.x<br/><br/>hibernate-core » 5.6.7.Final |  <br/><br/>5.6.15.Final | spring-data-jpa:3.2.x<br/><br/>hibernate-core » 6.3.1.Final |
| Spring Security | spring-security-core:5.6.2 |  5.7.11  | spring-security-core:6.2.0 |
| Jackson | Updated versions    | | Updated versions, Jakarta compatible |
| Apache Commons Codec<br/>CryptoServiceBase64<br/>Password encode/decode | 1.15 |    | 1.16.0 |

> JavaX **Relocated** Jakarta <sup>[mvn](https://mvnrepository.com/search?q=javax)</sup>

| Dependency [JavaX to Jakarta] | Spring Boot 2.6.6 | Spring Boot 3.2.0
| -- | -- | -- |
| Jakarta Servlet | javax.servlet:4.0.1 | jakarta.servlet:6.0.0             |
| Jakarta Persistence | javax.persistence:2.2.3 | jakarta.persistence:3.0.0 |
| Jakarta Annotations | javax.annotation:1.3.2 | jakarta.annotation:2.0.0   |
| Jakarta Transactions | javax.transaction:1.3 | jakarta.transaction:2.0.0 |
| JavaMail/Jakarta API JAR | javax.mail » javax.mail-api<br/>» [1.6.2](https://mvnrepository.com/artifact/javax.mail/javax.mail-api/1.6.2) | jakarta.mail » jakarta.mail-api<br/>» [2.1.2](https://mvnrepository.com/artifact/jakarta.mail/jakarta.mail-api/2.1.2) |
|  | com.sun.mail » javax.mail<br/>» [1.6.2](https://mvnrepository.com/artifact/com.sun.mail/javax.mail/1.6.2)<br/><br/>com.sun.mail » jakarta.mail<br/>» [1.6.7](https://mvnrepository.com/artifact/com.sun.mail/jakarta.mail/1.6.7) | - |


| Hibernate ORM | Spring Boot 2.x.X | Spring Boot 3.2.0
| -- | -- | -- |
| org.hibernate<br/>» hibernate-core | 5.6.7.Final | 6.3.1.Final |
| org.hibernate<br/>» hibernate-ehcache | 5.6.7.Final | - |

This artifact was moved to:
| From | To |
| :-- | :-- |
| [Commons Lang](https://mvnrepository.com/artifact/commons-lang/commons-lang)<br/>`commons-lang » commons-lang` » [`2.6`](https://mvnrepository.com/artifact/commons-lang/commons-lang/2.6) | [Apache Commons Lang](https://mvnrepository.com/artifact/org.apache.commons/commons-lang3)<br/>`org.apache.commons » commons-lang3` » [`3.13.0`](https://mvnrepository.com/artifact/org.apache.commons/commons-lang3/3.13.0) |
| [Bean Validation API](https://mvnrepository.com/artifact/javax.validation/validation-api)<br/>`javax.validation » validation-api` » [`2.0.1.Final`](https://mvnrepository.com/artifact/javax.validation/validation-api/2.0.1.Final) <br/> `javax.validation .@Valid; .ValidationException;` | [Jakarta Validation API](https://mvnrepository.com/artifact/jakarta.validation/jakarta.validation-api)<br/>`jakarta.validation » jakarta.validation-api` » [`3.0.2`](https://mvnrepository.com/artifact/jakarta.validation/jakarta.validation-api/3.0.2) <br/> `jakarta.validation .@Valid; .ValidationException;` |
| [MySQL Connector Java](https://mvnrepository.com/artifact/mysql/mysql-connector-java)<br/>mysql » mysql-connector-java  `8.0.28` | [MySQL Connector/J](https://mvnrepository.com/artifact/com.mysql/mysql-connector-j)<br/>com.mysql » mysql-connector-j `8.0.33`/`8.3.0` |
| [Group: QueryDSL](https://mvnrepository.com/artifact/com.querydsl)<br/>`com.querydsl` » querydsl-jpa<br/>`com.querydsl` » querydsl-apt | [Group: Mysema QueryDSL](https://mvnrepository.com/artifact/com.mysema.querydsl)<br/>com.mysema.querydsl » querydsl-jpa<br/>com.mysema.querydsl » querydsl-apt |
| org.springframework.security.oauth » spring-security-oauth2<br/>`2.1.6.RELEASE` -> `2.5.2.RELEASE` | org.springframework.security » spring-security-oauth2-client <br/>[Spring Boot Starter OAuth2 Client](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-oauth2-client) » [2.7.18](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-oauth2-client/2.7.18) has [5.7.11](https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-client/5.7.11) |

----

[REST Assured](https://mvnrepository.com/artifact/io.rest-assured/rest-assured): Java DSL for easy testing of REST services

```xml
<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>rest-assured</artifactId>
    <version>5.5.0</version> <!-- 3.0.5 -->
    <scope>test</scope>
</dependency>
```

----

#### Jakarta EE Migration:

Starting from Spring Boot 3.x, the framework has migrated from the `javax.*` namespace to the `jakarta.*` namespace as part of the transition to Jakarta EE 9.
For example, the `javax.annotation` package has been replaced with `jakarta.annotation`.



The `javax.annotation API` version `1.3.2` has effectively been replaced with `jakarta.annotation`. The move from `javax` to `jakarta` is part of the larger transition initiated by the **Eclipse Foundation**, which took stewardship of Java EE (now Jakarta EE). As a result, many of the APIs have been renamed and restructured under the Jakarta namespace.

> Jakarta Annotations: The `javax.annotation API` (previously version 1.3.2) is now provided through the `jakarta.annotation API` (version 1.3.3 or later).

Spring Boot

| `2.6.6` | `3.2.0` |
| :-- | :-- |
| `Javax Annotation API` » [1.3.2](https://mvnrepository.com/artifact/javax.annotation/javax.annotation-api/1.3.2) | `jakarta.annotation » jakarta.annotation-api` [2.1.1](https://mvnrepository.com/artifact/jakarta.annotation/jakarta.annotation-api/2.1.1) |

> Code Changes: When migrating from Spring Boot 2.6.6 to 3.2.0, developers need to update their code to use the new jakarta.* imports instead of javax.*.

----

Hi
```
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'rdbmsEntityManager' defined in class path resource [com/../config/DataSourceConfig.class]: Invocation of init method failed; nested exception is java.lang.NoClassDefFoundError: javax/validation/ValidatorFactory
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1804) ~[spring-beans-5.3.18.jar:5.3.18]

Caused by: java.lang.NoClassDefFoundError: javax/validation/ValidatorFactory
	at java.lang.Class.getDeclaredMethods0(Native Method) ~[?:?]
	at java.lang.Class.privateGetDeclaredMethods(Class.java:3402) ~[?:?]
	at java.lang.Class.getMethodsRecursive(Class.java:3543) ~[?:?]
	at java.lang.Class.getMethod0(Class.java:3529) ~[?:?]
	at java.lang.Class.getMethod(Class.java:2225) ~[?:?]
	at org.hibernate.cfg.beanvalidation.BeanValidationIntegrator.integrate(BeanValidationIntegrator.java:113) ~[hibernate-core-5.6.7.Final.jar:5.6.7.Final]
	at org.hibernate.internal.SessionFactoryImpl.<init>(SessionFactoryImpl.java:300) ~[hibernate-core-5.6.7.Final.jar:5.6.7.Final]
```

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
    <version>2.6.6</version>
    <exclusions>
        <exclusion>
            <groupId>javax.validation</groupId>
            <artifactId>validation-api</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

----




> [start.spring.io](https://start.spring.io/) :: org.springframework.boot:spring-boot-dependencies
`The managed version is 8.1.0 The artifact is managed in org.springframework.boot:spring-boot-dependencies:3.2.0`


<table>
  <tr>
    <th>Parent 2.6.6</th>
    <th>Parent 3.2.0</th>
    <th>Parent MyProject/SubModule</th>
  </tr>
  <tr>
    <td>
      <pre><code>
        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-parent&lt;/artifactId&gt;
            &lt;version&gt;2.6.6&lt;/version&gt;
            &lt;type&gt;pom&lt;/type&gt;
        &lt;/dependency&gt;
      </code></pre>
    </td>
    <td>
      <pre><code>
        &lt;dependency&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-parent&lt;/artifactId&gt;
            &lt;version&gt;3.2.0&lt;/version&gt;
            &lt;type&gt;pom&lt;/type&gt;
        &lt;/dependency&gt;
      </code></pre>
    </td>
    <td>
      <pre><code>
        &lt;parent&gt;
            &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
            &lt;artifactId&gt;spring-boot-starter-parent&lt;/artifactId&gt;
            &lt;version&gt;3.2.0&lt;/version&gt;
            &lt;relativePath /&gt; &lt;!-- lookup parent from repository --&gt;
        &lt;/parent&gt;
      </code></pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre><code>
        &lt;dependency&gt;
            &lt;groupId&gt;mysql&lt;/groupId&gt;
            &lt;artifactId&gt;mysql-connector-java&lt;/artifactId&gt;
            &lt;version&gt;${mysql.version}&lt;/version&gt;
            &lt;!-- &lt;mysql.version&gt;8.0.28&lt;/mysql.version&gt; --&gt;
            &lt;exclusions&gt;
                &lt;exclusion&gt;
                    &lt;groupId&gt;com.google.protobuf&lt;/groupId&gt;
                    &lt;artifactId&gt;protobuf-java&lt;/artifactId&gt;
                &lt;/exclusion&gt;
            &lt;/exclusions&gt;
        &lt;/dependency&gt;
      </code></pre>
    </td>
    <td>
      <pre><code>
        &lt;dependency&gt;
            &lt;groupId&gt;com.mysql&lt;/groupId&gt;
            &lt;artifactId&gt;mysql-connector-j&lt;/artifactId&gt;
            &lt;version&gt;${mysql.version}&lt;/version&gt;
            &lt;!-- &lt;mysql.version&gt;8.1.0&lt;/mysql.version&gt; --&gt;
            &lt;exclusions&gt;
                &lt;exclusion&gt;
                    &lt;groupId&gt;com.google.protobuf&lt;/groupId&gt;
                    &lt;artifactId&gt;protobuf-java&lt;/artifactId&gt;
                &lt;/exclusion&gt;
            &lt;/exclusions&gt;
        &lt;/dependency&gt;
      </code></pre>
    </td>
    <td>
      <pre><code>
        // The managed version is 8.1.0 The artifact is managed in org.springframework.boot:spring-boot-dependencies:3.2.0
        &lt;dependencies&gt; &lt;!-- Child Module whose parent is MyProject --&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;com.mysql&lt;/groupId&gt;
            &lt;artifactId&gt;mysql-connector-j&lt;/artifactId&gt;
        &lt;/dependency&gt;
        &lt;/dependencies&gt;
      </code></pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre><code>
        &lt;hazelcast.version&gt;4.2.4&lt;/hazelcast.version&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;com.hazelcast&lt;/groupId&gt;
            &lt;artifactId&gt;hazelcast&lt;/artifactId&gt;
            &lt;version&gt;${hazelcast.version}&lt;/version&gt;
        &lt;/dependency&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;com.hazelcast&lt;/groupId&gt;
            &lt;artifactId&gt;hazelcast-spring&lt;/artifactId&gt;
            &lt;version&gt;${hazelcast.version}&lt;/version&gt;
        &lt;/dependency&gt;
      </code></pre>
    </td>
    <td>
      <pre><code>
        &lt;hazelcast.version&gt;5.3.6&lt;/hazelcast.version&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;com.hazelcast&lt;/groupId&gt;
            &lt;artifactId&gt;hazelcast&lt;/artifactId&gt;
            &lt;version&gt;${hazelcast.version}&lt;/version&gt;
        &lt;/dependency&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;com.hazelcast&lt;/groupId&gt;
            &lt;artifactId&gt;hazelcast-spring&lt;/artifactId&gt;
            &lt;version&gt;${hazelcast.version}&lt;/version&gt;
        &lt;/dependency&gt;
      </code></pre>
    </td>
    <td>
      <pre><code>
        &lt;dependencyManagement&gt; &lt;!--parent--&gt;
        &lt;dependencies&gt;
        &lt;dependency&gt; &lt;!-- Duplicate dependencie to override the version --&gt;
            &lt;groupId&gt;com.hazelcast&lt;/groupId&gt;
            &lt;artifactId&gt;hazelcast&lt;/artifactId&gt;
            &lt;version&gt;${hazelcast.version}&lt;/version&gt;
        &lt;/dependency&gt;
        &lt;/dependencies&gt;
        &lt;/dependencyManagement&gt;

        &lt;dependencies&gt; &lt;!-- Child --&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;com.hazelcast&lt;/groupId&gt;
            &lt;artifactId&gt;hazelcast-spring&lt;/artifactId&gt;
        &lt;/dependency&gt;
        &lt;/dependencies&gt;
      </code></pre>
    </td>
  </tr>

  <tr>
    <td>
      <pre><code>
        Java code
      </code></pre>
    </td>
    <td>
      <pre><code>
        Java code
      </code></pre>
    </td>
    <td>
      <pre><code>
        Java code
      </code></pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre><code>
        Java code
      </code></pre>
    </td>
    <td>
      <pre><code>
        Java code
      </code></pre>
    </td>
    <td>
      <pre><code>
        Java code
      </code></pre>
    </td>
  </tr>
</table>
[org.springframework.security](https://mvnrepository.com/artifact/org.springframework.security) » [spring-security-oauth2-client](https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-client)