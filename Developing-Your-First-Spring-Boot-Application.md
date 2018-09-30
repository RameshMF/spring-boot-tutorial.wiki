In this article, we will learn how to develop a simple “Hello World!” web application that highlights some of Spring Boot’s key features. We use Maven to build this project since most IDEs support it.

Spring Boot 2.0.5.RELEASE requires Java 8 or 9 and Spring Framework 5.0.9.RELEASE or above. Spring Boot 2.0.5 RELEASE requires Maven 3.2+ so before we begin, open a terminal and run the following commands to ensure that you have valid versions of Java and Maven installed:

To Check Java Version
```
$ java -version
java version "1.8.0_102"
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)
```
To check the Maven version
```
$ mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /usr/local/Cellar/maven/3.3.9/libexec
Java version: 1.8.0_102, vendor: Oracle Corporation
```
Let's get started with our objective what we will build.

## What we’ll build
We’ll build a service that will accept HTTP GET requests at:
```
http://localhost:8080/greeting
```
and respond with a JSON representation of a greeting:
```
{"id":1,"content":"Hello, World!"}
```
We can customize the greeting with an optional name parameter in the query string:
```
http://localhost:8080/greeting?name=User
```
The name parameter value overrides the default value of "World" and is reflected in the response:
```
{"id":1,"content":"Hello, User!"}
```
## Tools and Technologies Used
* Spring Boot - 2.0.5.RELEASE
* JDK - 1.8 or later
* Spring Framework - 5.0.9 RELEASE
* Maven - 3.2+
* IDE - Eclipse or Spring Tool Suite (STS)

## 3. Creating and Importing a Project
There are many ways to create a Spring Boot application. The simplest way is to use Spring Initializr at http://start.spring.io/, which is an online Spring Boot application generator.

Look at the above diagram, we have specified following details:
* Generate: Maven Project
* Java Version: 1.8 (Default)
* Spring Boot:2.0.4
* Group: com.companyname
* Artifact: springbootcrudrest
* Name: springbootcrudrest
* Description: Rest API for a Simple User Management Application
* Package Name : com.companyname.springbootcrudrest
* Packaging: jar (This is the default value)
* Dependencies: Web, JPA, MySQL, DevTools

Once, all the details are entered, click on Generate Project button will generate a spring boot project and downloads it.
Next, Unzip the downloaded zip file and import it into your favorite IDE.



