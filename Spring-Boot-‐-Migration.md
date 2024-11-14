
> org.springframework.boot:spring-boot-dependencies
`The managed version is 8.1.0 The artifact is managed in org.springframework.boot:spring-boot-dependencies:3.2.0`



<table>
  <tr> <th>Parent 2.6.6</th> <th>Parent 3.2.0</th> <th>Parent MyProject/SubModule</th> </tr>

<tr>

<td><pre><code>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.6.6</version>
    <type>pom</type>
</dependency>

</code></pre></td>

<td><pre><code>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <type>pom</type>
</dependency>

</code></pre></td>

<td><pre><code>

<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>3.2.0</version>
	<relativePath /> <!-- lookup parent from repository -->
</parent>

</code></pre></td>

</tr>

<tr>

<td><pre><code>

<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
	<version>${mysql.version}</version>
	<!-- <mysql.version>8.0.28</mysql.version> -->
	<exclusions>
		<exclusion>
			<groupId>com.google.protobuf</groupId>
			<artifactId>protobuf-java</artifactId>
		</exclusion>
	</exclusions>
</dependency>

</code></pre></td>

<td><pre><code>

<dependency>
	<groupId>com.mysql</groupId>
	<artifactId>mysql-connector-j</artifactId>
	<version>${mysql.version}</version>
	<!-- <mysql.version>8.1.0</mysql.version> -->
	<exclusions>
		<exclusion>
			<groupId>com.google.protobuf</groupId>
			<artifactId>protobuf-java</artifactId>
		</exclusion>
	</exclusions>
</dependency>

</code></pre></td>

<td><pre><code>

// The managed version is 8.1.0 The artifact is managed in org.springframework.boot:spring-boot-dependencies:3.2.0
<dependencies> <!-- Child Module whose parent is MyProject -->
<dependency>
	<groupId>com.mysql</groupId>
	<artifactId>mysql-connector-j</artifactId>
</dependency>
<dependencies>

</code></pre></td>

</tr>



<tr>

<td><pre><code>

<hazelcast.version>4.2.4</hazelcast.version>
<dependency>
	<groupId>com.hazelcast</groupId>
	<artifactId>hazelcast</artifactId>
	<version>${hazelcast.version}</version>
</dependency>
<dependency>
	<groupId>com.hazelcast</groupId>
	<artifactId>hazelcast-spring</artifactId>
	<version>${hazelcast.version}</version>
</dependency>

</code></pre></td>

<td><pre><code>

<hazelcast.version>5.3.6</hazelcast.version>
<dependency>
	<groupId>com.hazelcast</groupId>
	<artifactId>hazelcast</artifactId>
	<version>${hazelcast.version}</version>
</dependency>
<dependency>
	<groupId>com.hazelcast</groupId>
	<artifactId>hazelcast-spring</artifactId>
	<version>${hazelcast.version}</version>
</dependency>

</code></pre></td>

<td><pre><code>


<dependencyManagement> //parent
<dependencies>
<dependency> <!-- Duplicate dependencie to override the version -->
	<groupId>com.hazelcast</groupId>
	<artifactId>hazelcast</artifactId>
	<version>${hazelcast.version}</version>
</dependency>
</dependencies>
</dependencyManagement>

<dependencies> // Child
<dependency>
	<groupId>com.hazelcast</groupId>
	<artifactId>hazelcast-spring</artifactId>
</dependency>
</dependencies>

</code></pre></td>

</tr>


<tr>

<td><pre><code>

Java code

</code></pre></td>

<td><pre><code>

Java code

</code></pre></td>

</tr>

<tr>

<td><pre><code>

Java code

</code></pre></td>

<td><pre><code>

Java code

</code></pre></td>

</tr>

</table>
