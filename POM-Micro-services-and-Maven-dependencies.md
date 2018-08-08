#### POM change to use Jetty instead of Tomcat

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <exclusions>
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jetty</artifactId>
    </dependency>
</dependencies>
```

---

`odotCore` is used as a Microservice [pom.xml](https://github.com/makotogo/odotCore/blob/master/pom.xml)
```xml
	<groupId>com.makotojava.learn</groupId>
	<artifactId>odotCore</artifactId>
	<version>1.0</version>
	<packaging>jar</packaging>


<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>1.5.2.RELEASE</version>
</parent>

<!-- spring-boot-starter-data-jpa, spring-jdbc -->
```

`SpringBootDemo` uses `odotCore` as parent [pom.xml](https://github.com/makotogo/SpringBootDemo/blob/master/pom.xml)
```xml
	<groupId>com.makotojava.learn</groupId>
	<artifactId>SpringBootDemo</artifactId>
	<version>1.0-SNAPSHOT</version>
	<packaging>jar</packaging>
	
<build>
	<plugins>
		<plugin>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-maven-plugin</artifactId>
			<version>${spring-boot.version}</version>
			<!-- NOTE: If you are not using the <parent> magic snippet, then you 
				MUST include this block with the repackage goal, or the JAR will not be executable. -->
			<executions>
				<execution>
					<goals>
						<goal>repackage</goal>
					</goals>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
<dependencies>
	<!-- odotCore -->
	<dependency>
		<groupId>com.makotojava.learn</groupId>
		<artifactId>odotCore</artifactId>
		<version>${odotCore.version}</version>
	</dependency>
	
	<!-- spring-boot-starter-web -->
</dependencies>
```

After the odotCore Maven build runs successfully, right-click on the SpringBootDemo project, choose Run As > Maven Build and specify the clean and package goals.

Run the executable JAR
```
java -jar target/SpringBootDemo-1.0-SNAPSHOT.jar
```