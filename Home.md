#### [Introduction to the Spring IoC container and beans](https://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/beans.html)

The **`org.springframework.beans`** and **`org.springframework.context`** packages are the basis for Spring Framework's IoC container.

> How many types of **IOC containers** are there in spring?

Spring Core Container Module provides the fundamental functionalities of the spring framework. It contains the following modules:
``` 
Spring Core, Spring Bean, SpEL (Spring Expression Language), Spring Context 
```

 * The **BeanFactory** interface provides an advanced configuration mechanism capable of managing any type of object. 
 * **ApplicationContext** is a sub-interface of BeanFactory. It adds easier integration with Spring's AOP features; message resource handling (for use in internationalization `i18n`), event publication; and application-layer specific contexts such as the `WebApplicationContext` for use in web applications.

Several implementations of the `ApplicationContext` interface are supplied out-of-the-box with Spring. In standalone applications it is common to create an instance of `ClassPathXmlApplicationContext` or `FileSystemXmlApplicationContext`.

```java
BeanFactory factory = new XmlBeanFactory(new ClassPathResource("applicationContext.xml"));
SpringBean bean1 = factory.getBean("beanId_constructor", SpringBean.class);

ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
SpringBean bean2 = context.getBean("beanId_setter", SpringBean.class);
```



In Spring, the **objects** that form the backbone of your application and that are **managed by the Spring IoC container are called beans**. A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container. Otherwise, a bean is simply one of many objects in your application. Beans, and the dependencies among them, are reflected in the _**configuration metadata**_ used by a container.
```xml
<bean id="beanId_setter" class="com.github.objects.SpringBean">
    <property name="id" value="777" />
    <property name="id" value="Yash" />
</bean>

<bean id="beanId_constructor" class="com.github.objects.SpringBean">
    <constructor-arg name="id" value="8787"/>
    <constructor-arg name="id" value="Yash"/>
</bean>
```
```java
Class<?> beanClass = Class.forName("com.github.objects.SpringBean");

SpringBean beanId_setter = (SpringBean) beanClass.newInstance();
beanId_setter.setId( id ); // Setting the bean properties.
beanId_setter.setName( name );

Constructor<?> beanConstructor = beanClass.getConstructor(Integer.TYPE, String.class);
SpringBean beanId_constructor = (SpringBean) beanConstructor.newInstance(id, name);
```

| BeanFactory | ApplicationContext |
| :-- | :-- |
| `org.springframework.`**`beans.factory`**`.BeanFactory` | `org.springframework.`**`context`**`.ApplicationContext` |
| It uses `Lazy` initialization | It uses `Eager / Aggressive` initialization |
| Beans are loaded and instantiated on-demand/lazy loading. That means during **`getBean()` method call** bean instances are created. | Beans are instantiated at the time of **container start-up**. If we specify prototype one bean instance is created at the time of container startup. But remaining bean instances are created when we call getBean() method. |
| It explicitly provides a resource object using the syntax	| It creates and manages resource objects on its own |
| It doesn’t supports internationalization (`i18n`) | It supports internationalization (`i18n`) |
| It doesn’t supports annotation based dependency |	It supports annotation based dependency |

> Dependency Injection / IoC Container

In Dependency Injection, you do not have to create your objects but have to **describe how they should be created**. You don’t connect your components and services together in the code directly, but describe which services are needed by which components in the configuration file. The IoC container will wire them up together.

Dependency Injection [design pattern](https://www.journaldev.com/1827/java-design-patterns-example-tutorial) allows us to remove the hard-coded dependencies and make our application loosely coupled, extendable and maintainable. We can implement dependency injection pattern to move the dependency resolution from compile-time to runtime.

> How configuration metadata is provided to the Spring container?

Configuration metadata can be provided to Spring container in following ways:

 1) **XML-Based configuration**: In Spring Framework, the dependencies and the services needed by beans are specified in configuration files which are in XML format. These configuration files usually contain a lot of bean definitions and application specific configuration options. They generally start with a bean tag.
   For [example](https://www.edureka.co/blog/interview-questions/spring-interview-questions/):

      ```xml
      <bean id="beanId_setter" class="com.github.objects.SpringBean">
          <property name="name" value="Yash" />
      </bean>
      ```

 2) **Annotation-Based configuration**: Instead of using XML to describe a bean wiring, you can configure the bean into the component class itself by using annotations on the relevant class, method, or field declaration. By default, annotation wiring is not turned on in the Spring container. So, you need to enable it in your Spring configuration file before using it. 
   For example:

      ```xml
      <beans>
      <context:annotation-config/> <!-- To use annotation based wiring -->
      <!-- bean definitions go here -->
      </beans>
      ```

 3) **Java-based configuration**: The key features in Spring Framework’s new Java-configuration support are @Configuration annotated classes and @Bean annotated methods. 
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

---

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
