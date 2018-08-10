_Java Keytool is a key and certificate management utility. It allows users to manage their own public/private key pairs and certificates. It also allows users to cache certificates. Java Keytool stores the keys and certificates in what is called a keystore. By default the Java keystore is implemented as a file. It protects private keys with a password. A Keytool keystore contains the private key and any certificates necessary to complete a chain of trust and establish the trustworthiness of the primary certificate._

_Each certificate in a Java keystore is associated with a unique alias. When creating a Java keystore you will first create the .jks file that will initially only contain the private key. You will then generate a CSR and have a certificate generated from it. Then you will import the certificate to the keystore including any root certificates. Java Keytool also several other functions that allow you to view the details of a certificate or list the certificates contained in a keystore or export a certificate._

---

#### Creating self-signed certificates for the TLS communication <sup>[docs.bmc.com](https://docs.bmc.com/docs/PATROLAgent/113/creating-self-signed-certificates-for-the-tls-communication-766671155.html)</sup>

_A self-signed certificate is a certificate that is signed with its own private key. Self-signed certificates can be used to encrypt data just like the CA-signed certificates, but the users are shown a warning that says the certificate is not trusted by their computer or browser. Therefore, use self-signed certificates only if you do not need to prove your service identity to its users (e.g. non-production or non-public servers)._

There are various tools available to generate self-signed certificates. Following section lists some of them:

* Create key store and trust store using Oracle keytool. For more information, see the following documentation:
   * Oracle documentation: [_Generating a key store and a trust store_](https://docs.oracle.com/cd/E19509-01/820-3503/ggfgo/index.html)
   * Oracle documentation: [_Creating a key store in JKS format_](http://docs.oracle.com/cd/E19509-01/820-3503/ggfen/index.html)
   * Oracle JAVA Tutorial: [_Generating keys_](http://docs.oracle.com/javase/tutorial/security/toolsign/step3.html)
* Create security certificates using open source tool [_OpenSSL tool_](https://www.openssl.org/).
* Create security certificates using Mozilla NSS tool. For more information, see [_NSS Tools certutil_](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/tools/NSS_Tools_certutil).

----

#### Code Signer <sup>Jar Signing Certificate</sup>

[_Distinguished-Name Information_](https://docs.oracle.com/javase/tutorial/security/toolsign/step3.html)
<br />_If you use the preceding keystore command, you will be prompted for your distinguished-name information. Following are the prompts; the bold indicates what you should type._

Type the following command in your command window to create a keystore named examplestore and to generate keys:
```
keytool -genkey -keystore examplestore -alias signFiles
```

```
C:\Program Files\Java\jdk1.6.0_45\bin>keytool.exe -genkey -keystore worldClasseskeys -alias yash
Enter keystore password: <tomcatpass>
Re-enter new password:   <tomcatpass>
What is your first and last name?
  [Unknown]:  Yash
What is the name of your organizational unit?
  [Unknown]:  worldClasses
What is the name of your organization?
  [Unknown]:  IT
What is the name of your City or Locality?
  [Unknown]:  HYD
What is the name of your State or Province?
  [Unknown]:  TELANGANA
What is the two-letter country code for this unit?
  [Unknown]:  IN
Is CN=Yash, OU=worldClasses, O=IT, L=HYD, ST=TELANGANA, C=IN correct?
  [no]:  YES

Enter key password for <yash>
        (RETURN if same as keystore password): <tomcatpass>
Re-enter new password: <tomcatpass>
```

[_Sign the JAR File_](https://docs.oracle.com/javase/tutorial/security/toolsign/step4.html)
<br />Now you are ready to sign the JAR file. Type the following in your command window to sign the JAR file Count.jar, using the private key in the keystore entry aliased by signFiles, and to name the resulting signed JAR file sCount.jar:
```
jarsigner -keystore examplestore -signedjar sCount.jar Count.jar signFiles 
```
You will be prompted for the store password and the private key password.

> _Note: The jarsigner tool extracts the certificate from the keystore entry whose alias is signFiles and attaches it to the generated signature of the signed JAR file._

worldClasses_CodeSign «
```
jarsigner.exe -keystore D:\worldClasseskeys.jks D:\Tomcats\tomcat-7.0.37\webapps\ROOT\LearnJava.jar yash
```

----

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

----

#### [Configure SSL](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-configure-ssl)

SSL can be configured declaratively by setting the various server.ssl.* properties, typically in application.properties or application.yml. The following example shows setting SSL properties in application.properties:
```properties
server.port                   = 8443
server.ssl.key-store          = classpath:keystore.jks
server.ssl.key-store-password = secret
server.ssl.key-password       = another-secret
```