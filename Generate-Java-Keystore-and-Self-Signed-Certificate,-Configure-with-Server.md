
WHAT DOES SSL NEED FOR? <sup>[SSL RadisOL](https://radisol.ru/en/ssl?gs=11330)</sup>
<br />People use SSL to protect data at the Internet. Data transmission occurs over a secure protocol HTTPS between users browser and hosters server when SSL enabled. These data may be decrypted using special key only. For example, you need SSL if your site is online shop and it receives and sends funds or keeps customers personal data.

#### Generate a self-signed SSL certificate
_We are encrypting our network traffic, so we need a certificate to encrypt the traffic and a keystore to put the certificate in._<br />
_Since we are developers, let’s generate a self-signed certificate to get started quickly with development of our application. By default java is shipped with a <kbd>[keytool](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/keytool.html)</kbd> which can generate self-signed-certificates and create a keystore._

> The two most common formats used for keystores are:
> * **JKS**, a proprietary format specific for Java
> * **PKCS12**, an industry standard format.

_Use the following command to create a **JKS keystore**:_

```shell
keytool -genkeypair -alias mylocal-tomcat -keyalg RSA -keysize 2048 -validity 3650
        -keystore keystore.jks
```
_Use the following command to create a **PKCS12 keystore**:_

```shell
keytool -genkeypair -alias mylocal-tomcat -keyalg RSA -keysize 2048 -validity 3650
        -keystore keystore.p12 -storetype PKCS12
```

> JKS used to be the default choice, but now Oracle recommends to adopt the PKCS12 format.

You then will be asked to enter a password for the _keystore_. It must have at least 6 characters.
```
Enter keystore password: <tomcat>
Re-enter new password:   <tomcat>
```

Note: For security reasons you should not set your key or keystore passwords on the command line, because they can be intercepted more easily that way.

Tested with:
```shell
D:\Yashwanth>keytool -genkeypair -alias mylocal-tomcat -keyalg RSA -keysize 2048 -validity 3650 -keystore keystore.jks
Enter keystore password:
Re-enter new password:
What is your first and last name?
  [Unknown]:
What is the name of your organizational unit?
  [Unknown]:
What is the name of your organization?
  [Unknown]:
What is the name of your City or Locality?
  [Unknown]:
What is the name of your State or Province?
  [Unknown]:
What is the two-letter country code for this unit?
  [Unknown]:
Is CN=Unknown, OU=Unknown, O=Unknown, L=Unknown, ST=Unknown, C=Unknown correct?
  [no]:  y

Enter key password for <mylocal-tomcat>
        (RETURN if same as keystore password):
Re-enter new password:
```

#### Single line of Command to generate JKS <sup>[opencodez.com](https://www.opencodez.com/java/implement-2-way-authentication-using-ssl.htm)</sup>
Create a JKS file for Server with below command on your shell or command prompt. Please make sure to change the information like company, location etc as per your need

```
keytool -genkey -alias MyServer -keyalg RSA -validity 1825 -keystore "MyServer.jks" -storetype JKS
-dname "CN=myserver.com,OU=My Company Name,O=My Organization,L=My Location,ST=My State,C=My Country Short Code" 
-keypass password -storepass password
```

_At the end of this operation, we’ll get a keystore containing a brand new SSL certificate. To check the content of the keystore, we can use keytool again:_
```
keytool -list -v -keystore keystore.jks
```
_To test the content of a keystore following the PKCS12 format, you can use the following command:_
```
keytool -list -v -storetype pkcs12 -keystore keystore.p12
```
KeyTool list:
```
D:\Yashwanth>keytool -list -v -keystore keystore.jks
Enter keystore password: <tomcat>

Keystore type: JKS
Keystore provider: SUN

Your keystore contains 1 entry

Alias name: mylocal-tomcat
Creation date: Aug 10, 2018
Entry type: PrivateKeyEntry
Certificate chain length: 1
```
----

By default your Spring Boot embedded Tomcat container will have HTTP on port 8080 enabled. _**Spring Boot lets you configure HTTP or HTTPS in the application.properties, but not both at once.**_ If you want to enable both you will need to configure at least one programmatically. The Spring Boot reference documentation recommends configuring HTTPS in the application.properties since it’s the more complicated than HTTP.

#### [Configure SSL](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-configure-ssl)

SSL can be configured declaratively by setting the various server.ssl.* properties, typically in <kbd>**application.properties**</kbd> or <kbd>**application.yml**</kbd>.
<br />The following example shows setting SSL properties in <kbd>application.properties</kbd> file under `src/main/resources` of your Spring Boot application:
```properties
server.port                   = 8443
server.ssl.key-store          = classpath:keystore.jks
server.ssl.key-store-password = secret
server.ssl.key-password       = another-secret

server.ssl.keyAlias           = mylocal-tomcat
server.ssl.keyStoreType       = PKCS12
```
We can configure Spring Boot using the <kbd>application.yml</kbd> file located in the `src/main/resources` folder.
```yml
server:
  port: 8443
  ssl:
    enabled: true
    key-alias: mylocal-tomcat
    key-password: tomcat
    key-store: classpath:keystore.jks
    key-store-provider: SUN
    key-store-type: JKS
    key-store-password: tomcat
```

----

Refere links:

 * https://memorynotfound.com/spring-boot-configure-tomcat-ssl-https/
 * https://drissamri.be/blog/java/enable-https-in-spring-boot/
 * https://www.thomasvitale.com/https-spring-boot-ssl-certificate/
 * https://www.opencodez.com/java/implement-2-way-authentication-using-ssl.htm