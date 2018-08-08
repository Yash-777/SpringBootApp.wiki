#### [Create a Maven project in Eclipse](https://www.boraji.com/how-to-download-sources-and-javadoc-with-maven-in-eclipse)

1) Go to New menu → Other.. → Maven → Maven Project and click on Next.
2) Select archetype as **`maven-architype-quickstart`** and click on Next.
3) In the next wizard, add project information like:
	```
	Gorup ID    : com.github.yash777         <Domain Name>
	Artifact ID : SpringProjectName          <Project Name>
	Version     : 0.0.1-SNAPSHOT             <Project Release Version>
	Package     : com.github.yash777.springprojectname
	```
    Selecting the Maven artifact settings <sup>[IBM POST](https://www.ibm.com/developerworks/library/j-spring-boot-basics-perry/index.html)</sup>

    <img src="https://www.ibm.com/developerworks/library/j-spring-boot-basics-perry/Figure-3.png" alt="Screenshot of the New Project dialog for selecting the Maven archetype settings." height="640">

4) Open pom.xml file and write the required modules dependencies, After changes in pom.xml update your project. To update maven project, right click on project → Maven → Update Project...
    <img src="https://www.boraji.com/sites/default/files/maven/maven-source-dwn4.png" height="500">
   
5) To download sources for dependencies of maven project, right click on project → Maven → Download Sources.
    <img src="https://www.boraji.com/sites/default/files/maven/maven-source-dwn6.png" height="500">

----

Add STS plugin to Eclipse and Create project.

1) New menu → Other.. → Spring → Spring Starter Project and click on Next.
2) In the next wizard, add project information like:
	```
	Gorup ID    : com.github.yash777         <Domain Name>
	Artifact ID : SpringProjectName          <Project Name>
	Version     : 0.0.1-SNAPSHOT             <Project Release Version>
	Package     : com.github.yash777.SpringProjectName
	```
3) In the next wizard, Select Spring Boot Version and Select the required Boot modules, then click on finish.