
> `spring-boot-starter-parent` <sup>[mvnrepository](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-parent)</sup>, `spring-boot-dependencies` <sup>[mvnrepository](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-dependencies)</sup>

> 2.6.6 <sup>[parent.pom](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-parent/2.6.6/spring-boot-starter-parent-2.6.6.pom)</sup>

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.6.6</version>
    <type>pom</type>
</dependency>
	<dependency>
		<groupId>javax.validation</groupId>
		<artifactId>validation-api</artifactId>
	</dependency>
<dependency>
<groupId>jakarta.validation</groupId>
<artifactId>jakarta.validation-api</artifactId>
<version>${jakarta-validation.version}</version>
<!-- <jakarta-validation.version>2.0.2</jakarta-validation.version> -->
</dependency>

```

> 3.2.0 <sup>[parent.pom](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-starter-parent/3.2.0/spring-boot-starter-parent-3.2.0.pom)</sup>

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <type>pom</type>
</dependency>
	<!-- This artifact was moved to: jakarta.validation » jakarta.validation-api -->
	<dependency>
		<groupId>jakarta.validation</groupId>
		<artifactId>jakarta.validation-api</artifactId>
<version>${jakarta-validation.version}</version>
<!-- <jakarta-validation.version>3.0.2</jakarta-validation.version> -->
	</dependency>
```

> While Upgrading from `2.6.6` to `3.2.0`. To resolve we have upgraded to `3.4.0`.
> > [ERROR] Non-resolvable import POM: Could not find artifact io.rest-assured:rest-assured-bom:pom:3.0.5 in sonatype-nexus-releases (https://oss.sonatype.org/content/repositories/releases) `@ org.springframework.boot:spring-boot-dependencies:3.2.0`, C:\Users\ymerugu\.m2\repository\org\springframework\boot\spring-boot-dependencies\3.2.0\spring-boot-dependencies-3.2.0.pom
