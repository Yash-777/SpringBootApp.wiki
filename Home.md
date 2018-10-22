> How many types of **IOC containers** are there in spring?

 * **BeanFactory**: _BeanFactory is like a factory class that contains a collection of beans. It instantiates the bean whenever asked for by clients_.
 * **ApplicationContext**: _The ApplicationContext interface is built on top of the BeanFactory interface. It provides some extra functionality on top BeanFactory_.

```java
BeanFactory factory = new XmlBeanFactory(new ClassPathResource("applicationContext.xml"));

ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
```

| BeanFactory | ApplicationContext |
| :-- | :-- |
| `org.springframework.`**`beans.factory`**`.BeanFactory` | `org.springframework.`**`context`**`.ApplicationContext` |
| It uses `Lazy` initialization | It uses `Eager / Aggressive` initialization |
| It explicitly provides a resource object using the syntax	| It creates and manages resource objects on its own |
| It doesn’t supports internationalization (`i18n`) | It supports internationalization (`i18n`) |
| It doesn’t supports annotation based dependency |	It supports annotation based dependency |

> Dependency Injection / IoC Container

In Dependency Injection, you do not have to create your objects but have to **describe how they should be created**. You don’t connect your components and services together in the code directly, but describe which services are needed by which components in the configuration file. The IoC container will wire them up together.

> How configuration metadata is provided to the Spring container?

Configuration metadata can be provided to Spring container in following ways:

 * XML-Based configuration: In Spring Framework, the dependencies and the services needed by beans are specified in configuration files which are in XML format. These configuration files usually contain a lot of bean definitions and application specific configuration options. They generally start with a bean tag.
   For example:

      ```xml
      <bean id="studentbean" class="org.edureka.firstSpring.StudentBean">
       <property name="name" value="Edureka"></property>
      </bean>
      ```

 * Annotation-Based configuration: Instead of using XML to describe a bean wiring, you can configure the bean into the component class itself by using annotations on the relevant class, method, or field declaration. By default, annotation wiring is not turned on in the Spring container. So, you need to enable it in your Spring configuration file before using it. 
   For example:

      ```xml
      <beans>
      <context:annotation-config/> <!-- To use annotation based wiring -->
      <!-- bean definitions go here -->
      </beans>
      ```

 * Java-based configuration: The key features in Spring Framework’s new Java-configuration support are @Configuration annotated classes and @Bean annotated methods. 
    1. @Bean annotation plays the same role as the <bean/> element. 
    2. @Configuration classes allows to define inter-bean dependencies by simply calling other @Bean methods in the same class.
  For example:

      ```java
      @Configuration
      public class StudentConfig { 
        @Bean
        public StudentBean myStudent() {
           return new StudentBean();
        }
      }
      ```

The Spring Framework supports five scopes. They are:

 * Singleton: This provides scope for the bean definition to single instance per Spring IoC container.
 * Prototype: This provides scope for a single bean definition to have any number of object instances.
 * Request: This provides scope for a bean definition to an HTTP-request.
 * Session: This provides scope for a bean definition to an HTTP-session.
 * Global-session: This provides scope for a bean definition to an Global HTTP-session.

The last three are available only if the users use a web-aware ApplicationContext.

**@Autowired** : When you create more than one bean of the same type and want to wire only one of them with a property  you can use the **@Qualifier** annotation along with @Autowired to remove the ambiguity by specifying which exact bean should be wired. `@Autowired @Qualifier(emp1)`

**@RequestMapping** annotation is used for mapping a particular HTTP request method to a specific class/ method in controller that will be handling the respective request. This annotation can be applied at both levels:
 * Class level : Maps the URL of the request
 * Method level: Maps the URL as well as HTTP request method

> What are the different components of a Spring application?
A Spring application, generally consists of following components:

 * Interface: It defines the functions.
 * Bean class: It contains properties, its setter and getter methods, functions etc.
 * Aspect Oriented Programming (AOP): Provides the functionality of cross-cutting concerns.
 * Bean Configuration File: Contains the information of classes and how to configure them.
 * User program: It uses the function.
