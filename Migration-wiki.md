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

