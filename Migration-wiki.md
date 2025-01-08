
#### [JSR-000107 JCACHE - Java Temporary Caching API Compatible Implementations](https://jcp.org/aboutJava/communityprocess/implementations/jsr107/index.html)

 * Ehcache - https://github.com/ehcache/ehcache-jcache [ehcache - ehcache.xml](https://www.ehcache.org/documentation/2.8/integrations/hibernate.html#enable-second-level-cache-and-query-cache-settings), []()
 * Redisson - http://redisson.org/
 * cache2k - https://cache2k.org/
 * Hazelcast - http://download.hazelcast.com/downloads/hazelcast-3.3.1.zip<br/>Docs: http://docs.hazelcast.org/docs/3.3/manual/html-single/hazelcast-documentation.html#hazelcast-jcache-implementation <br/>Maven:
```xml
<groupId>com.hazelcast</groupId>
<artifactId>hazelcast</artifactId>
<version>3.3.1</version>
```

<details>
  <summary> DB Exceptions: <code>DataIntegrityViolationException, EntityExistsException, SQLIntegrityConstraintViolationException</code></summary>

**`org.springframework.dao.DataIntegrityViolationException`**: A different object with the same identifier value was already associated with the session : [User#37]; nested exception is `javax.persistence.EntityExistsException`: A different object with the same identifier value was already associated with the session : [User#37]

```java
@Setter @Getter
@jakarta.persistence.MappedSuperclass
public class BaseEntity {
  @Column(name = "CreatedDate") @CreationTimestamp
  private Timestamp createdDate;
  
  @Column(name = "UpdatedDate" ) @UpdateTimestamp
  private Timestamp updatedDate;
}

@Table(name = "User")
public class User extends BaseEntity implements Serializable {
  private static final long serialVersionUID = 1L;

  @Id
  @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "idGeneratorSeq")
  @SequenceGenerator(name = "idGeneratorSeq", sequenceName = "User_Sequence", initialValue=5, allocationSize = 1)
  @Column(name = "Id")  
  private Long id;
  
  @ManyToMany // jakarta/javax.persistence.ManyToMany @JoinTable @JoinColumn
  @JoinTable( // @ManyToMany relationship with Address
      name = "user_address", // the name of the join table
      joinColumns = @JoinColumn(name = "user_id"), // the join column for this entity
      inverseJoinColumns = @JoinColumn(name = "address_id") // the join column for the Address entity
    )
  private List<Address> address;
```

> Problem:
 * In DB `User_Sequence` value is at 36.
 * User Table contains records with max id is 60, In between some records are deleted. (32, 37, 39 ids are present in DB)
  
> Solution:
1. _Update the value to max(id) of `user` table._
```sql
update User_Sequence set next_val= (select max(id)+1 from User);
```

2. In User table change the generator value to 

```java
// ***** Best Solution Caused by: java.sql.SQLIntegrityConstraintViolationException: Duplicate entry '37' for key 'feature.PRIMARY'
@GeneratedValue(strategy=GenerationType.IDENTITY)  
@Id @Column(name = "Id")
private Long id;
```


```sql
ALTER TABLE `productcategory` CHANGE COLUMN `Id` `Id` BIGINT NOT NULL AUTO_INCREMENT ;
```
> **`ERROR 1833`**: Cannot change column 'Id': used in a `foreign key constraint` 'user_address_ibfk_1' of table '`user_address`'
```sql
SET FOREIGN_KEY_CHECKS = 0;
ALTER TABLE `productcategory` CHANGE COLUMN `Id` `Id` BIGINT NOT NULL AUTO_INCREMENT ;
SET FOREIGN_KEY_CHECKS = 1;
```

</details>

-----
If the exception BeanCurrentlyInCreationException is still being thrown, it's likely because of Spring's internal bean creation process, which attempts to resolve circular dependencies when it encounters them. This can happen because Spring tries to resolve dependencies eagerly, which leads to issues when beans depend on each other in a circular fashion.

To handle circular dependencies properly and prevent the exception from being thrown, there are a few things you can try:

 * Avoid Eager Initialization: By default, Spring tries to eagerly initialize beans. In the case of circular dependencies, this can lead to the BeanCurrentlyInCreationException. You can change Spring’s bean initialization strategy to avoid this issue.
 * Use `@Lazy` annotation: You can mark one of the dependencies with `@Lazy` to break the circular dependency, making one bean lazy-loaded rather than eagerly initialized.
 * Programmatically Handle Circular Dependencies: We can also implement a more specific check for circular dependencies and deal with it in a way that doesn't involve Spring’s bean creation process causing an exception.

> Key Steps to Fix the Issue:
* Mark Beans as **`@Lazy`**: In case of circular dependencies, marking one of the beans as @Lazy can resolve the issue by delaying the instantiation of the bean until it's needed.
 * Avoid Using Circular Dependencies in Constructor Injection: Circular dependencies are often easier to resolve when `using setter injection rather than constructor injection`.

-----

#### [Circular References Prohibited by Default from SpringBoot 2.6.0](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.6.0-M2-Release-Notes#circular-references-prohibited-by-default) <sup>[Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-Older-Release-Notes)</sup>

Circular references between beans are now prohibited by default<sup>**SpringBoot** [**`Spring-framework`**] ([**`2.5.9`**](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.5.9/spring-boot-dependencies-2.5.9.pom) [`5.3.15`]), ([**`2.6.0`**](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/2.6.0/spring-boot-dependencies-2.6.0.pom) [`5.3.13`])</sup>. If your application fails to start due to a BeanCurrentlyInCreationException you are strongly encouraged to update your configuration to break the dependency cycle. If you are unable to do so, circular references can be allowed again by setting spring.main.allow-circular-references to true, or using the new setter methods on SpringApplication and SpringApplicationBuilder This will restore 2.5’s behaviour and automatically attempt to break the dependency cycle.

> How Circular References Were Handled in Previous Versions (Spring 5.x and Before) Spring Boot 2.x:

 * Spring 5.x allowed circular dependencies by default.
 * When circular dependencies were detected, Spring would resolve them by creating a proxy or using setter injection.

> Change in Spring Framework 6 (Spring Boot 3.x):
 * Starting from Spring Framework 6, circular dependencies are no longer allowed by default.
 * The configuration property `spring.main.allow-circular-references=true`, which was used to enable circular reference resolution in `Spring Boot 2.x`, was removed in `Spring Boot 3.x` (which is built on Spring Framework 6).

> Why This Change Was Made:
 * Circular dependencies are often considered a bad design practice because they introduce tight coupling between components, which can lead to maintenance challenges and can make the system harder to test and scale.
 * By disallowing circular dependencies, Spring is enforcing looser coupling between components, which leads to more maintainable and modular code.

> What Happens If a Circular Dependency Is Detected in Spring 6 (Spring Boot 3.x)?
If Spring detects a circular dependency during bean initialization, it will throw an exception, such as:

```vbnet
org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'beanName': 
  Unsatisfied dependency expressed through field 'dependencyField'; nested exception is 
org.springframework.beans.factory.BeanCurrentlyInCreationException: Error creating bean with name 'beanName': 
  Requested bean is currently in creation: Is there an unresolvable circular reference?
```
> How to Log Circular Dependency Issues with Details:
Although there is no built-in way to disable the circular dependency check, you can log all circular dependency issues in the Spring context initialization by enabling DEBUG logging for Spring Bean initialization.

In `application.properties`:

```properties
logging.level.org.springframework.beans.factory=DEBUG
logging.level.org.springframework.context.annotation=DEBUG
```

You'll likely see something like this in your logs:

```lua
DEBUG 12345 --- [ main] o.s.b.f.s.DefaultListableBeanFactory     : 
 : Creating shared instance of singleton bean 'beanName'
 : Eagerly caching bean 'beanName' as a singleton
 : Post-processing bean definition 'beanName'
 : Creating bean instance for 'beanName'
 : Circular reference detected: 'beanName' depends on 'dependencyBeanName'
 : Circular dependency detected between 'beanName' and 'dependencyBeanName'
```


In summary, `Spring Boot 3.x` introduces **`stricter handling of circular dependencies`** and other improvements, as it is built on `Spring Framework 6`. This means that circular references are less likely to be tolerated and require intervention such as `@Lazy`, `constructor injection`, or refactoring to avoid the circular dependency.

In `Spring Boot 3.x`, the **`spring.main.allow-circular-references=true`** property has been removed as part of the stricter handling of circular dependencies introduced by `Spring Framework 6`. This change means that, unlike in previous versions of Spring Boot, the framework `no longer allows circular references by default`, `even if the allow-circular-references property is set to true`.

Why spring.main.allow-circular-references=true No Longer Works:

 * `Spring Boot 3.x` uses `Spring Framework 6`, which has removed support for circular references.
 * The property `spring.main.allow-circular-references=true` was used in earlier versions to disable checks for circular dependencies. However, with the `strict changes in Spring 6`, this property is no longer valid, and circular dependencies are now detected and prevented by default.

Changes to Dependency Injection Proxy Mechanism:

 * In `Spring Boot 3.x`, if you're using circular dependencies with `autowiring`, you might notice a difference in how proxies are created. In `Spring Boot 2.x`, proxy beans (typically `CGLIB proxies` or `JDK dynamic proxies`) were used to solve circular dependencies by proxying one bean during the initialization of the other.
 * In `Spring Boot 3.x`, this behavior is **stricter**, and you might need to use `@Lazy` or other annotations to break circular dependencies, or refactor your beans to eliminate direct circular dependencies.

Options for Avoiding Strict Dependency Check in Spring Boot 3.x:

  If you need to avoid circular dependency checks in Spring Boot 3.x, there are alternative solutions you can consider. However, note that bypassing circular dependency checks is generally discouraged, as circular dependencies often indicate poor design, which can lead to maintenance challenges in the future.

Here are your options:

1. Refactor Your Bean Design:
The best solution is to refactor your code to remove circular dependencies altogether. Here are some approaches:

   * **Use Interfaces**: Create interfaces for your dependencies to decouple them.
   * **Break Large Beans into Smaller Ones**: If a bean has too many dependencies or responsibilities, consider breaking it down into smaller, more focused beans that are less likely to create circular dependencies.
   * **Move Logic into Separate Services**: If two services are tightly coupled, introduce a third service that decouples their logic.

2. Use **`@Lazy`** to Break the Circular Dependency:
In many cases, you can break the circular dependency by marking one of the dependencies as **`@Lazy`**. This defers the initialization of the bean, breaking the circular reference at runtime.

For example, if you have two beans A and B that depend on each other, you can make the injection of one bean lazy:

```java
@Component
public class A {
    @Autowired
    @Lazy
    private B b;
}

@Component
public class B {
    @Autowired
    private A a;
}
```
This will cause lazy initialization of one of the beans, which will help to avoid the circular dependency.
> Lazy initialization means that Spring will only create and inject the bean when it’s needed, rather than eagerly initializing it at startup.

A circular dependency occurs when a bean A depends on another bean B, and the bean B depends on bean A as well:

```
Bean A → Bean B → Bean A

Of course, we could have more beans implied:

Bean A → Bean B → Bean C → Bean D → Bean E → Bean A
```
Let’s say we **`don’t have a circular dependency`**. We instead have something like this: `Bean A → Bean B → Bean C`.
<br/>Spring will create bean C, then create bean B (and inject bean C into it), then create bean A (and inject bean B into it).

But with a circular dependency, Spring cannot decide which of the beans should be created first since they depend on one another. In these cases, Spring will raise a **`BeanCurrentlyInCreationException`** while loading context.


Updated Dependency Management for Jakarta EE:

 * Spring Boot 3.x switches from `javax.* to jakarta. namespaces*` as part of the transition to Jakarta EE 9. This impacts several dependencies and introduces changes in bean annotations, JPA, and servlet configurations.
 * For example, `javax.persistence.*` has changed to `jakarta.persistence.*`, and JPA entities and servlet configurations now need to be updated to follow this new namespace.

| Javax  | Jakarta |
| :-- | :-- |
| javax.servlet.ServletInputStream<br/>javax.servlet.http.HttpServletRequest | jakarta.servlet.ServletInputStream<br/>jakarta.servlet.http.HttpServletRequest |
| javax.websocket.server.PathParam | jakarta.websocket.server.PathParam |
| javax.annotation.PostConstruct | jakarta.annotation.PostConstruct |
| **`javax.sql.DataSource`** | **`javax.sql.DataSource`** |
| javax.persistence.* (Entity) | jakarta.persistence.* (EntityManager) |
| javax.transaction.* | jakarta.transaction.* |

