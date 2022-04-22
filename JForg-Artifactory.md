#### WELCOME TO JFROG

**Start for free** Sign in using Github : `https://jfrog.com/start-free/`

Cloud - Get Your Free DevOps Platform Environment.
 * Universal management of binaries, packages, and dependencies (JFrog Artifactory)
 * Software workflow automation with powerful CI/CD (JFrog Pipelines)
 * Security scanning to identify open source security vulnerabilities (JFrog Xray)

> Set up your DevOps Platform Environment

![SetUp_DevOps Env](https://user-images.githubusercontent.com/17373064/164706892-4fb5e570-f9c5-4f0b-9706-f09154c13b09.png)

> Once Singup is complete you will receive mail:

```
Login information
Platform URL: https://yash777.jfrog.io
Username: yashwanth.merugu@gmail.com
For community support and technical assistance please visit JFrog on Stack Overflow.

You're receiving this email because you have recently created a new JFrog FREE subscription. If this wasn't you, please ignore this email.
```

![Verify Account](https://user-images.githubusercontent.com/17373064/164706418-dbee9452-559a-4fac-b82e-60abf6bad1e3.png)


Login from Github Central : `https://yash777.jfrog.io/ui/login/`

#### Download Setting.xml file from JForg

![JForg Artifactory Settings XML file](https://user-images.githubusercontent.com/17373064/164705754-6c84347a-4058-482e-af45-bbad2fe315d8.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 http://maven.apache.org/xsd/settings-1.2.0.xsd" xmlns="http://maven.apache.org/SETTINGS/1.2.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <servers>
    <!--
	<server>
      <username>${security.getCurrentUsername()}</username>
      <password>${security.getEscapedEncryptedPassword()!"*** Insert encrypted password here ***"}</password>
      <id>central</id>
    </server>
    <server>
      <username>${security.getCurrentUsername()}</username>
      <password>${security.getEscapedEncryptedPassword()!"*** Insert encrypted password here ***"}</password>
      <id>snapshots</id>
	</server>
	-->
    <server>
      <username>yashwanth.merugu@gmail.com</username>
      <password>AKCp8mYUszYVCAQdksTSfsvf7hUBLjfsfqJ9DH99N32aDBzv1rUteoPh2HJfiXzYRKowBwZyn</password>
      <id>central</id>
    </server>
    <server>
      <username>yashwanth.merugu@gmail.com</username>
      <password>AKCp8mYUszYVCAQdksTSfsvf7hUBLjfsfqJ9DH99N32aDBzv1rUteoPh2HJfiXzYRKowBwZyn</password>
      <id>snapshots</id>
    </server>
  </servers>
  <profiles>
    <profile>
      <repositories>
        <repository>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
          <id>central</id>
          <name>default-maven-virtual</name>
          <url>https://yash777.jfrog.io/artifactory/default-maven-virtual</url>
        </repository>
        <repository>
          <snapshots />
          <id>snapshots</id>
          <name>default-maven-virtual</name>
          <url>https://yash777.jfrog.io/artifactory/default-maven-virtual</url>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
          <id>central</id>
          <name>default-maven-virtual</name>
          <url>https://yash777.jfrog.io/artifactory/default-maven-virtual</url>
        </pluginRepository>
        <pluginRepository>
          <snapshots />
          <id>snapshots</id>
          <name>default-maven-virtual</name>
          <url>https://yash777.jfrog.io/artifactory/default-maven-virtual</url>
        </pluginRepository>
      </pluginRepositories>
      <id>artifactory</id>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>artifactory</activeProfile>
  </activeProfiles>
</settings>
```