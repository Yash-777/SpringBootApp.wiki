#### [Spring Cloud Config Server](https://cloud.spring.io/spring-cloud-config/multi/multi__spring_cloud_config_server.html)
_Spring Cloud Config Server provides an HTTP resource-based API for external configuration (name-value pairs or equivalent YAML content). The server is embeddable in a Spring Boot application, by using the **@EnableConfigServer** annotation. Consequently, the following application is a config server:_

ConfigServer.java. 
```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServer {
  public static void main(String[] args) {
    SpringApplication.run(ConfigServer.class, args);
  }
}
```

| Config Server | Vault |
| :--: | :--: |
| ![](https://mromeh.files.wordpress.com/2017/12/manage-distributed-configuration-and-secrets-with-spring-cloud-and-vault-spring-io-2017-10-638.jpg?w=636) | ![](https://image.slidesharecdn.com/sicherindiecloudmitangularundspringboot-170522184825/95/sicher-in-die-cloud-mit-angular-und-spring-boot-karlsruher-entwicklertag-2017-45-638.jpg?cb=1495479114) |

---

Links
 * [Intro to Spring Cloud Config Server](https://dzone.com/articles/intro-to-spring-cloud-config-server)
 * [Microservices and Spring Cloud Config Server](https://dzone.com/articles/microservices-and-spring-cloud-config-server)
