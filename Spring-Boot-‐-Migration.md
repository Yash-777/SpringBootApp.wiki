
---------------

> [XML Formatter](https://www.freeformatter.com/xml-formatter.html#before-output), [textcompare xml](https://www.textcompare.org/xml/)

```java
public class FindClassBelongsToJarFile {
  public static void main(String[] args) {
    Class<?> klass = java.lang.String.class;
    findJarFile(klass);
  }
  public static String findJarFile(Class<?> klass) {
    java.net.URL jarLocation = klass.getResource('/' + klass.getName().replace('.', '/') + ".class");
    System.out.println("jarLocation:"+jarLocation);
    return jarLocation.toString();
  }
}
```

#### [Spring Boot Starter Parent](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-parent) 

Java Version Compatibility:

 * Spring Boot 2.6.x supports Java 8, 11, and 17.
 * Spring Boot 3.2.0 requires a minimum of Java 17.

> [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)<sup>[baeldung.com](https://www.baeldung.com/spring-boot-3-migration)</sup>: Before you start the upgrade, make sure to upgrade to the latest available 2.7.x version. Spring Boot 3.0 marks a major milestone for the framework, bringing several important modifications to its core components.

| Dependency | Spring Boot 2.6.6<sup>[dependencies](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.6.6/spring-boot-dependencies-2.6.6.pom)</sup> | Spring Boot 2.7.18<sup>[dependencies](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.7.18/spring-boot-dependencies-2.7.18.pom)</sup> | Spring Boot 3.2.0<sup>[dependencies](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/3.2.0/spring-boot-dependencies-3.2.0.pom)</sup> |
| :-- | -- | -- | -- |
| Spring Framework<br/>spring-framework.version | 5.3.18 | 5.3.31<br/>[spring-framework-bom-5.3.31](https://repo1.maven.org/maven2/org/springframework/spring-framework-bom/5.3.31/spring-framework-bom-5.3.31.pom)<br/> » org.springframework:spring-jdbc<br/> » org.springframework:spring-tx | 6.1.1 |
| Spring Data JPA<br/><br/>Hibernate » org.hibernate | spring-data-jpa:2.6.x<br/><br/>hibernate-core » 5.6.7.Final |  <br/><br/>5.6.15.Final | spring-data-jpa:3.2.x<br/><br/>hibernate-core » 6.3.1.Final |
| Spring Security | spring-security-core:5.6.2 |  [org.springframework.security](https://mvnrepository.com/artifact/org.springframework.security) <br/>» [spring-security-bom](https://mvnrepository.com/artifact/org.springframework.security/spring-security-bom) » 5.7.11<br/>`spring-security-oauth2-client`<br/>`spring-security-oauth2-jose`  | spring-security-core:6.2.0 |
| Jackson | Updated versions    | | Updated versions, Jakarta compatible |
| Apache Commons Codec<br/>CryptoServiceBase64<br/>Password encode/decode | 1.15 |    | 1.16.0 |

> JavaX **Relocated** Jakarta <sup>[mvn](https://mvnrepository.com/search?q=javax)</sup>

| Dependency [JavaX to Jakarta] | Spring Boot 2.6.6 | Spring Boot 3.2.0 |
| -- | -- | -- |
| Jakarta Servlet | javax.servlet:4.0.1 | jakarta.servlet:6.0.0             |
| Jakarta Persistence | javax.persistence:2.2.3 | jakarta.persistence:3.0.0 |
| Jakarta Annotations | javax.annotation:1.3.2 | jakarta.annotation:2.0.0   |
| Jakarta Transactions | javax.transaction:1.3 | jakarta.transaction:2.0.0 |
| JavaMail/Jakarta API JAR<br/>&nbsp;**Developers**&nbsp;&nbsp;[Mail Clients](https://mvnrepository.com/open-source/mail-clients)<br/>&nbsp;&nbsp;1. Oracle | **javax.mail » javax.mail-api** » [1.6.2](https://mvnrepository.com/artifact/javax.mail/javax.mail-api/1.6.2)<br/>**jakarta.mail » jakarta.mail-api** » 1.6.7 | jakarta.mail » jakarta.mail-api » [2.1.2](https://mvnrepository.com/artifact/jakarta.mail/jakarta.mail-api/2.1.2) |
| Sun JavaMail API<br/>&nbsp;**Developers**<br/>&nbsp;&nbsp;1. Oracle<br/>&nbsp;&nbsp;2. Eclipse Foundation | com.sun.mail » javax.mail » [1.6.2](https://mvnrepository.com/artifact/com.sun.mail/javax.mail/1.6.2)<br/>**com.sun.mail » jakarta.mail »** [1.6.7](https://mvnrepository.com/artifact/com.sun.mail/jakarta.mail/1.6.7) | - |

----
----

When migrating from Spring Boot 2.x to Spring Boot 3.x, particularly in relation to Hibernate, there are several key changes. These changes primarily align with the updates to Spring Framework 6 and Java 17 (as Spring Boot 3.x requires JDK 17 or later). Additionally, Hibernate 6.x is the default persistence provider in Spring Boot 3.x, and there are changes to the way JPA and Hibernate are integrated and configured.

| Hibernate ORM | Spring Boot 2.x.X<sup>[2.7.18.pom](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.7.18/spring-boot-dependencies-2.7.18.pom)</sup> | Spring Boot 3.2.0<sup>[3.2.0.pom](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/3.2.0/spring-boot-dependencies-3.2.0.pom)</sup> | Spring Boot 3.3.3<sup>[3.3.3.pom](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/3.3.3/spring-boot-dependencies-3.3.3.pom)</sup> |
| -- | -- | -- | -- |
| org.hibernate » hibernate-core | 5.6.7.Final | 6.3.1.Final |  |
| org.hibernate » hibernate-ehcache<br/>Deprecate hibernate-ehcache module as it is using Ehcache 2 as its back-end,<br/>which is deprecated itself in favor of Ehcache 3. | 5.6.7.Final | [Depricated](https://hibernate.atlassian.net/browse/HHH-12441) | Deprecate |
|


<details>
  <summary>second-level cache <code>Ehcache 2 (hibernate-ehcache), Ehcache 3 (hibernate-jcache)</code></summary>

A classic way to reduce the number of accesses to the database is to use a second-level cache, allowing data cached in memory to be shared between sessions.

By nature, a second-level cache tends to undermine the ACID properties of transaction processing in a relational database. We don’t use a distributed transaction with two-phase commit to ensure that changes to the cache and database happen atomically. So a second-level cache is often by far the easiest way to improve the performance of a system, but only at the cost of making it much more difficult to reason about concurrency. And so the cache is a potential source of bugs which are difficult to isolate and reproduce.

```properties
hibernate.cache.use_second_level_cache = true
hibernate.cache.use_query_cache = true
```

> [Hibernate 5.x doc](https://docs.jboss.org/hibernate/orm/5.6/userguide/html_single/Hibernate_User_Guide.html#caching) [`ehcache2.xml`](https://www.ehcache.org/documentation/2.8/integrations/hibernate.html#enable-second-level-cache-and-query-cache-settings)<sup>[Ref1](https://www.digitalocean.com/community/tutorials/hibernate-ehcache-hibernate-second-level-cache)</sup>

```properties
hibernate.cache.region.factory_class = org.hibernate.cache.ehcache.EhCacheRegionFactory
net.sf.ehcache.configurationResourceName = ehcache2.xml
```

```xml
<ehcache xmlns:xsi="https://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="ehcache.xsd" updateCheck="true"
    monitoring="autodetect" dynamicConfig="true">

    <diskStore path="java.io.tmpdir/ehcache" />

    <defaultCache maxEntriesLocalHeap="10000" eternal="false"
        timeToIdleSeconds="120" timeToLiveSeconds="120" diskSpoolBufferSizeMB="30"
        maxEntriesLocalDisk="10000000" diskExpiryThreadIntervalSeconds="120"
        memoryStoreEvictionPolicy="LRU" statistics="true">
        <persistence strategy="localTempSwap" />
    </defaultCache>

    <cache name="com.yash.db.entities.Address" maxEntriesLocalHeap="10000" eternal="false"
        timeToIdleSeconds="5" timeToLiveSeconds="10">
        <persistence strategy="localTempSwap" />
    </cache>

    <cache name="org.hibernate.cache.internal.StandardQueryCache"
        maxEntriesLocalHeap="5" eternal="false" timeToLiveSeconds="120">
        <persistence strategy="localTempSwap" />
    </cache>

    <cache name="org.hibernate.cache.spi.UpdateTimestampsCache"
        maxEntriesLocalHeap="5000" eternal="true">
        <persistence strategy="localTempSwap" />
    </cache>
</ehcache>

<!-- <?xml version="1.0" encoding="UTF-8"?>
<ehcache>

    <defaultCache maxElementsInMemory="10000" eternal="false" 
        timeToIdleSeconds="600" timeToLiveSeconds="300" />

    <cache  name="com.yash.db.entities.Address"
        maxElementsInMemory="10000" eternal="false" 
        timeToIdleSeconds="300" timeToLiveSeconds="600"  overflowToDisk="true" />
</ehcache> -->
```

----

> [Hibernate 6.x doc](https://docs.jboss.org/hibernate/orm/6.5/introduction/html_single/Hibernate_Introduction.html#second-level-cache) `ehcache3-jsr107.xml` <sup>[HHH-12531](https://hibernate.atlassian.net/browse/HHH-12531), [HHH-12635](https://hibernate.atlassian.net/browse/HHH-12635) JCache XML</sup>

```properties
hibernate.cache.region.factory_class=org.hibernate.cache.jcache.internal.JCacheRegionFactory
hibernate.javax.cache.provider=org.ehcache.jsr107.EhcacheCachingProvider
hibernate.javax.cache.uri=ehcache3-jsr107.xml
```

ehcache3-jsr107.xml
```xml
<<config
    xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
    xmlns='http://www.ehcache.org/v3'
    xmlns:jsr107='http://www.ehcache.org/v3/jsr107'
    xsi:schemaLocation="
        http://www.ehcache.org/v3 http://www.ehcache.org/schema/ehcache-core-3.5.xsd
        http://www.ehcache.org/v3/jsr107 http://www.ehcache.org/schema/ehcache-107-ext-3.5.xsd">

 <service>
   <jsr107:defaults enable-management="true" enable-statistics="true"/>
 </service>

 <cache-template name="defaultCacheTemplate">
    <expiry>    <tti unit="seconds">1800</tti>      </expiry>
    <resources> <heap unit="entries">100000</heap>  </resources>
 </cache-template>

 <cache-template name="shortLivedDefaultCacheTemplate">
    <expiry>    <tti unit="seconds">60</tti>        </expiry>
    <resources> <heap unit="entries">1000000</heap> </resources>
 </cache-template> 
 
 <cache alias="default-query-results-region">
    <expiry>    <tti unit="seconds">1200</tti>      </expiry>
    <heap>1024</heap>
 </cache>

 <cache alias="default-update-timestamps-region">
   <expiry>  <none />  </expiry>
  <heap>4096</heap>
 </cache>

 <cache alias="org.hibernate.cache.spi.UpdateTimestampsCache">
   <expiry>  <none />  </expiry>
  <heap>4096</heap>
 </cache>

 <cache alias="com.yash.db.entities.Address" uses-template="defaultCacheTemplate"/>

</config>
```

<details>
  <summary>Maven Dependencies <code>Ehcache 2 (hibernate-ehcache), Ehcache 3 (hibernate-jcache)</code></summary>

```xml
<!-- Conditional Dependency Inclusion (Profiles)
  If you want to exclude a dependency dynamically based on the environment or profile, you can use Maven profiles.
  This allows you to specify dependencies that are only included in certain environments.
   -->
<profiles> <!-- 5.6.15.Final to 6.5.2.Final   -->
  <profile>
    <id>localdb5x</id>
    <activation>
      <activeByDefault>false</activeByDefault>
      <jdk>17</jdk>
    </activation>
    <properties>
      <spring-boot-starter-data-jpa>2.7.18</spring-boot-starter-data-jpa>
      <mysql.connector.j>8.0.33</mysql.connector.j>
      <querydsl.apt.classifier>jpa</querydsl.apt.classifier>
      <querydsl.apt.version>5.0.0</querydsl.apt.version>
      <ehcache.version>2.10.9.2</ehcache.version>
      <hibernate.5x.version>5.6.15.Final</hibernate.5x.version>
      <hibernate.ehcache.version>5.6.15.Final</hibernate.ehcache.version>
    </properties>
    <dependencies>
      <!-- Hibernate EHCache API -->
      <dependency>
        <groupId>org.hibernate</groupId>
        <artifactId>hibernate-ehcache</artifactId>
        <version>${hibernate.ehcache.version}</version>
        <!-- <scope>${hibernate-ehcache.scope}</scope> -->
      </dependency>
      <!-- EHCache Core APIs -->
      <dependency>
        <groupId>net.sf.ehcache</groupId>
        <artifactId>ehcache</artifactId>
        <version>${ehcache.version}</version>
      </dependency>
      <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-jpa</artifactId>
        <version>${querydsl.version}</version>
      </dependency>
      <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-apt</artifactId>
        <version>${querydsl.apt.version}</version>
      </dependency>
    </dependencies>
  </profile>
  <profile>
    <id>localdb6x</id>
    <activation>
      <activeByDefault>true</activeByDefault>
      <jdk>17</jdk>
    </activation>
    <properties>
      <spring-boot-starter-data-jpa>3.3.3</spring-boot-starter-data-jpa>
      <mysql.connector.j>8.3.0</mysql.connector.j>
      <hibernate.6x.version>6.5.2.Final</hibernate.6x.version>
      <hibernate.jcache.version>6.5.2.Final</hibernate.jcache.version>
      <querydsl.apt.version>5.1.0</querydsl.apt.version>
    </properties>
    <dependencies>
      <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-jcache</artifactId>
        <version>${hibernate.jcache.version}</version>
      </dependency>
      <dependency>
        <groupId>org.ehcache</groupId>
        <artifactId>ehcache</artifactId>
        <version>${ehcache3.version}</version>
        <classifier>jakarta</classifier>
      </dependency>
      <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-jpa</artifactId>
        <version>${querydsl.version}</version>
        <classifier>jakarta</classifier>
      </dependency>
      <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-apt</artifactId>
        <version>${querydsl.apt.version}</version>
        <classifier>jakarta</classifier>
      </dependency>
    </dependencies>
  </profile>
</profiles>
<properties>
  <!-- Default properties (common for all profiles) -->
  <!-- <hibernate.version>5.6.15.Final</hibernate.version> -->
</properties>
<dependencies>
  <dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>compile</scope>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
    <version>${spring-boot-starter-data-jpa}</version>
    <scope>compile</scope>
  </dependency>
</dependencies>
```

</details>

</details>

> Hibernate Core Changes, When migrating from Hibernate `5.x` to Hibernate `6.x` (`JPA 2.x to JPA 3.x` with the switch from `javax to jakarta`)

<details>
  <summary>Namespace Change <code>(javax to jakarta)</code> from Hibernate 5.x to 6.x</summary>

Namespace Change (javax to jakarta)

 * In JPA 2.x (javax namespace), the annotations like @Entity, @ManyToMany, @OneToMany, etc., were part of the javax.persistence package.
 * Starting with Jakarta EE 9, all the JPA annotations moved to the jakarta.persistence namespace. Therefore, if you are migrating to Hibernate 6.x (which implements JPA 3.x), you need to switch your imports from javax.persistence to jakarta.persistence.

```
import javax.persistence.   ->   import jakarta.persistence.
@javax.persistence.         ->   @jakarta.persistence.
import javax.transaction.   ->   import jakarta.transaction.

javax.sql.DataSource  (Not changed)
javax.persistence.EntityManager -> jakarta.persistence.EntityManager
javax.persistence.Entity        -> jakarta.persistence.Entity
```

</details>

<details>
  <summary>Change on Relationship <code>'@ManyToMany' and is directly annotated '@JoinColumn' (specify '@JoinColumn' inside '@JoinTable' or '@CollectionTable')</code></summary>

When migrating from Hibernate `5.x` to Hibernate `6.x` (`JPA 2.x to JPA 3.x` with the switch from `javax to jakarta`), consider the following:

 * **Update imports**: Change from `javax.persistence` to `jakarta.persistence` throughout your project.
 * **Check entity mappings**: Ensure @ManyToMany relationships are correctly mapped and that any custom @JoinTable or @JoinColumn configurations still work as expected.

> Fetching Strategies:

 * fetch operations on `@ManyToMany` associations, especially when using `LAZY or EAGER` loading, may have changed subtly in Hibernate 6.x, offering more fine-grained control over fetching strategies.
 * The default fetch type for a `@ManyToMany` relationship is still `LAZY` unless explicitly specified as `EAGER`.

The primary change when moving from Hibernate 5.x to 6.x in terms of `@ManyToMany` relationships is the switch from `javax.persistence` to `jakarta.persistence` annotations due to the **JPA 3.0** specification change (Jakarta EE). However, the underlying functionality for mapping and querying many-to-many relationships remains largely the same, with some enhancements and internal optimizations in Hibernate 6.x.

Key things to remember:
 * Change your imports to `jakarta.persistence`.
 * Ensure that `@ManyToMany` relationships use `@JoinTable and @JoinColumn` correctly.
 * Hibernate 6.x introduces improvements, but your relationship mappings will likely remain compatible.

```
Hibernate 6.x Below code leads to error:
@jakarta.persistence.ManyToMany
@jakarta.persistence.JoinColumn(name="address_Id")

Property 'com.yash.db.entities.User.address' is a '@ManyToMany' and is directly annotated '@JoinColumn' 
   (specify '@JoinColumn' inside '@JoinTable' or '@CollectionTable')
```

> Example of @ManyToMany Relationship in Hibernate **6.x** (`Jakarta Persistence`)

User Entity (Owning side of the relationship)
```java
import jakarta.persistence.*;
import java.util.List;

@Entity
public class User {

    @Id
    private Long id;
    private String name;

    // Many-to-many relationship with Address
    @ManyToMany
    @JoinTable(
        name = "user_address", // Join table name
        joinColumns = @JoinColumn(name = "user_id"), // Foreign key column for the owning entity (User)
        inverseJoinColumns = @JoinColumn(name = "address_id") // Foreign key column for the inverse entity (Address)
    )
    private List<Address> addresses;

    // Getters and setters
}
```
Address Entity (Inverse side of the relationship) : In the Address entity, you typically don't need to define the @ManyToMany relationship again because it's already defined on the User side. However, if you want to specify it explicitly on the Address entity as well (optional), you can do so:

```java
import jakarta.persistence.*;

@Entity
public class Address {

    @Id
    private Long id;
    private String street;
    private String city;

    // Many-to-many relationship with User
    @ManyToMany(mappedBy = "addresses") // Refers to the "addresses" field in the User entity
    private List<User> users;

    // Getters and setters
}
```

</details>


<details>
  <summary>Dialects and Database Compatibility - Key Changes in <code>hibernate.dialect</code> from Hibernate 5.x to 6.x</summary>

When upgrading from Hibernate 5.x to Hibernate 6.x, one of the key changes involves the hibernate.dialect property, which specifies the dialect Hibernate uses to communicate with the underlying database.

```properties
# LocalContainerEntityManagerFactoryBean -> HibernateJpaVendorAdapter
#spring.jpa.properties.hibernate.dialect= org.hibernate.dialect.MySQLDialect
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL8Dialect
spring.jpa.database-platform = org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto = update
hibernate.hbm2ddl.auto = update
#hibernate.hbm2ddl.auto=validate
```

Dialect Changes: Here’s a summary of the changes for the most common database dialects:

| Database | Hibernate 5.x Dialect | Hibernate 6.x Dialect |
| :-- | :-- | :-- |
| MySQL | org.hibernate.dialect.MySQLDialect | org.hibernate.dialect.MySQL8Dialect | 
| PostgreSQL | org.hibernate.dialect.PostgreSQLDialect | org.hibernate.dialect.PostgreSQL95Dialect | 
| Oracle | org.hibernate.dialect.Oracle12cDialect | org.hibernate.dialect.Oracle12cDialect (no change) | 
| SQL Server | org.hibernate.dialect.SQLServer2012Dialect | org.hibernate.dialect.SQLServerDialect | 

Common Dialect Changes in Hibernate 6.x:

 * **MySQL**: The MySQLDialect in Hibernate 5.x is replaced by MySQL8Dialect in Hibernate 6.x. This change accommodates the new features and capabilities introduced in MySQL 8, _such as JSON support and changes in the SQL syntax_.

 * **PostgreSQL**: The PostgreSQLDialect in Hibernate 5.x is replaced by PostgreSQL95Dialect in Hibernate 6.x. This is mainly to reflect the changes in PostgreSQL's SQL features after version 9.5, which introduced a number of advanced capabilities.

 * **SQL Server**: The SQL Server dialect changes are relatively minor, but it’s still worth updating to the latest version (SQLServerDialect) in Hibernate 6.x.

```
Caused by: java.lang.ClassNotFoundException: Could not load requested class : org.hibernate.dialect.MySQL5Dialect
	at org.hibernate.boot.registry.classloading.internal.AggregatedClassLoader.findClass(AggregatedClassLoader.java:216)
            ~[hibernate-core-6.5.2.Final.jar:6.5.2.Final]

Caused by: java.lang.ClassNotFoundException: Could not load requested class : org.hibernate.dialect.MySQL5Dialect
```

```java
static String entitiesPackage = "com.yash.db.entities";
@Bean @Primary
public LocalContainerEntityManagerFactoryBean rdbmsEntityManager() {
    System.out.println("Creating rdbmsEntityManager Bean......................");
    LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
    em.setDataSource( getHikariCP() );
    em.setPackagesToScan( entitiesPackage );
    HibernateJpaVendorAdapter vendorAdapter = new HibernateJpaVendorAdapter();
    em.setJpaVendorAdapter(vendorAdapter);
    HashMap<String, Object> properties = new HashMap<>();
    /*
Caused by: java.lang.ClassNotFoundException: Could not load requested class : org.hibernate.dialect.MySQL5Dialect
//properties.put("hibernate.dialect", "org.hibernate.dialect.MySQL5Dialect");
     */
    properties.put("hibernate.dialect", "org.hibernate.dialect.MySQL8Dialect");
    properties.put("hibernate.hbm2ddl.auto", "update");
    properties.put("hibernate.show_sql", "true");
    em.setJpaPropertyMap(properties);
    return em;
}
```

</details>

----


Maven scope and classifier issues:

 * **compile**: Default scope, meaning the dependency is available in both the `compile classpath` and `runtime classpath`.
 * **provided**: The dependency is provided by the runtime environment (e.g., a servlet container) and `is not packaged in the final artifact`.
 * **runtime**: The dependency is required at runtime but `not at compile time`.
 * **test**: The dependency is only available for compiling and running tests.
 * **system**: Similar to provided, but requires a local file path to the JAR file.

<details>
  <summary>Maven <b>POM.xml</b> build configuration issues</summary>

----

> Check Your Query Implementation to avoid exception _JpaUserDaoImpl.java:[24,58] incompatible types: `jakarta.persistence.EntityManager` cannot be converted to `javax.persistence.EntityManager`_

Ensure that you are using the correct version of JPAQuery. If you're using the newer `Jakarta versions`, your JPAQuery class should also be compatible with `jakarta.persistence.EntityManager`. Make sure that you have the appropriate version of the query builder library you are using.

```java
import jakarta.persistence.EntityManager;
import com.querydsl.jpa.impl.JPAQuery;

// Correct usage with Jakarta EntityManager
JPAQuery<User> userQuery = new JPAQuery<>(entityManager);
```

```xml
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-jpa</artifactId>
    <version>${querydsl.version}</version>
    <classifier>jakarta</classifier>
</dependency>
```

> Maven dependency scope provided - `Caused by: java.lang.ClassNotFoundException: org.springframework.orm.jpa.JpaVendorAdapter`

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
  <version>3.3.3</version>
  <scope>compile</scope>
</dependency>
```

----

</details>

<details>
  <summary>Flyway Migration Script</summary>

> Flyway can collect all the details it needs to run any database migration from a configuration files

Run the Flyway Clean Command Manually

Try running the Flyway clean command manually from the command line to check if the error persists. If you're using Maven, you can run:

```bash
mvn flyway:clean
```
This will give you more detailed output about what's going wrong. You can also enable debugging to get even more insight:
```bash
mvn -X flyway:clean
```

```
Run as Maven Build: Flyway Clean Migrate -X

Main
Base Dir: ${workspace_loc:/my-db}
GOALS: --non-recursive -Dflyway.configFiles=resources/flywayConfig/flyway.conf -Dflyway.locations=filesystem:resources/mySQL_Migration flyway:clean flyway:migrate
```
Ensure the `flyway.conf` file is well-formed.

```conf
flyway.createSchemas=true
flyway.url=jdbc:mysql://localhost:3306/
flyway.user=root
flyway.password=root
flyway.schemas=myappschema
flyway.placeholderReplacement=false
```

Flyway Maven plugin

```xml
<plugin>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-maven-plugin</artifactId>
    <version>8.5.13</version>
    <dependencies>
        <!-- Flyway -->
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
            <version>8.5.13</version>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-mysql</artifactId>
            <version>8.5.13</version>
        </dependency>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.3.0</version>
        </dependency>
    </dependencies>
</plugin>
```

</details>

----

This artifact was moved to:
| From | To |
| :-- | :-- |
| [Commons Lang](https://mvnrepository.com/artifact/commons-lang/commons-lang)<br/>`commons-lang » commons-lang` » [`2.6`](https://mvnrepository.com/artifact/commons-lang/commons-lang/2.6) | [Apache Commons Lang](https://mvnrepository.com/artifact/org.apache.commons/commons-lang3)<br/>`org.apache.commons » commons-lang3` » [`3.13.0`](https://mvnrepository.com/artifact/org.apache.commons/commons-lang3/3.13.0) |
| [Bean Validation API](https://mvnrepository.com/artifact/javax.validation/validation-api)<br/>`javax.validation » validation-api` » [`2.0.1.Final`](https://mvnrepository.com/artifact/javax.validation/validation-api/2.0.1.Final) <br/> `javax.validation .@Valid; .ValidationException;` | [Jakarta Validation API](https://mvnrepository.com/artifact/jakarta.validation/jakarta.validation-api)<br/>`jakarta.validation » jakarta.validation-api` » [`3.0.2`](https://mvnrepository.com/artifact/jakarta.validation/jakarta.validation-api/3.0.2) <br/> `jakarta.validation .@Valid; .ValidationException;` |
| [MySQL Connector Java](https://mvnrepository.com/artifact/mysql/mysql-connector-java)<br/>mysql » mysql-connector-java  `8.0.28` | [MySQL Connector/J](https://mvnrepository.com/artifact/com.mysql/mysql-connector-j)<br/>com.mysql » mysql-connector-j `8.0.33`/`8.3.0` |
| [Group: QueryDSL](https://mvnrepository.com/artifact/com.querydsl)<br/>`com.querydsl` » querydsl-jpa<br/>`com.querydsl` » querydsl-apt | [Group: Mysema QueryDSL](https://mvnrepository.com/artifact/com.mysema.querydsl)<br/>com.mysema.querydsl » querydsl-jpa<br/>com.mysema.querydsl » querydsl-apt |
| org.springframework.security.oauth » spring-security-oauth2<br/>`2.1.6.RELEASE` -> `2.5.2.RELEASE` | org.springframework.security » spring-security-oauth2-client <br/>[Spring Boot Starter OAuth2 Client](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-oauth2-client) » [2.7.18](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-oauth2-client/2.7.18) has [5.7.11](https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-client/5.7.11) |
| [junit](https://mvnrepository.com/artifact/junit) » junit - Max [`4.13.2`](https://mvnrepository.com/artifact/junit/junit/4.13.2) | [org.junit.jupiter](https://mvnrepository.com/artifact/org.junit.jupiter) » junit-jupiter-api - [5.11.3](https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-api/5.11.3)  |
| [org.hamcrest](https://mvnrepository.com/artifact/org.hamcrest) » hamcrest-all - 1.3<br/>A self-contained hamcrest jar containing all of the sub-modules in a single artifact. | [org.hamcrest](https://mvnrepository.com/artifact/org.hamcrest) » hamcrest 2.2 <br/>Core API and libraries of hamcrest matcher framework. |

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

| [Javax Annotation API](https://mvnrepository.com/artifact/javax.annotation/javax.annotation-api) » `2.6.6` | [Jakarta Annotations API](https://mvnrepository.com/artifact/jakarta.annotation/jakarta.annotation-api) » `3.2.0` |
| :-- | :-- |
| `javax.annotation` »  `javax.annotation-api` » [1.3.2](https://mvnrepository.com/artifact/javax.annotation/javax.annotation-api/1.3.2) | `jakarta.annotation » jakarta.annotation-api` [2.1.1](https://mvnrepository.com/artifact/jakarta.annotation/jakarta.annotation-api/2.1.1) |

> Code Changes: When migrating from Spring Boot 2.6.6 to 3.2.0, developers need to update their code to use the new jakarta.* imports instead of javax.*.

----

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

----

[org.springframework.security](https://mvnrepository.com/artifact/org.springframework.security) » [spring-security-oauth2-client](https://mvnrepository.com/artifact/org.springframework.security/spring-security-oauth2-client)

```java
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;
import org.springframework.context.annotation.Configuration;
@Configuration
public class WebConfig extends WebMvcConfigurerAdapter {
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/home").setViewName("home");
    }
    
    @Override
    protected void configure2(HttpSecurity http) throws Exception {
        String[] match = {"/inbound-job/**", "/register/**", "/password", "/reset/**", "/translation/**", "/login", "/country",
            "/user/401", "/mock/**", "/actuator/**"};
        http.csrf()
            .disable()
            .authorizeRequests() // authorizeHttpRequests
                .antMatchers(match).permitAll() // Spring 6 - requestMatchers()
                .anyRequest()
                .authenticated()
            .and()
            .exceptionHandling()
                .authenticationEntryPoint(authenticationEntryPoint)
                .accessDeniedHandler(accessDeniedHandler)
            .and()
            .sessionManagement()
                .maximumSessions(MAXIMUM_SESSIONS).maxSessionsPreventsLogin(false).expiredUrl("/user/401")
                .sessionRegistry(sessionRegistry());
        
        http.addFilter(basicAuthenticationFilter()); // AuthenticationFilter
        http.headers().frameOptions().sameOrigin();
        http.headers().httpStrictTransportSecurity().requestMatcher(AnyRequestMatcher.INSTANCE).maxAgeInSeconds(MAX_AGE_SECONDS).includeSubDomains(true);
        http.headers().addHeaderWriter(new StaticHeadersWriter("X-Content-Security-Policy","default-src 'self'"));
    }
    // Other customizations...
    
}
```

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/home").setViewName("home");
    }
    // Other customizations...  
}
```