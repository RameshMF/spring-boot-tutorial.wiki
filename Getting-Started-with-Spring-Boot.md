In this article, we will discuss what is Spring Boot, what are its goals, key features, create a simple Spring boot application, spring boot advantages etc.

## What is Spring Boot?
Spring Boot is an opinionated framework that helps developers build Spring-based applications quickly and easily. The main goal of Spring Boot is to quickly create Spring-based applications without requiring developers to write the same boilerplate configuration again and again.

We can use Spring Boot to create Java applications that can be started by using java -jar or more traditional war deployments. We also provide a command line tool that runs “spring scripts”.

## Spring Boot Primary Goals

* Provide a radically faster and widely accessible getting-started experience for all Spring development.
* Be opinionated out of the box but get out of the way quickly as requirements start to diverge from the defaults.
* Provide a range of non-functional features that are common to large classes of projects (such as embedded servers, security, metrics, health checks, and externalized configuration).
* Absolutely no code generation and no requirement for XML configuration.

## Key Spring Boot features
* Spring Boot starters
* Spring Boot autoconfiguration
* Elegant configuration management
* Spring Boot actuator
* Easy-to-use embedded servlet container support

### Spring Boot Starters
Spring Boot offers many starter modules to get started quickly with many of the commonly used technologies, like SpringMVC, JPA, MongoDB, Spring Batch, SpringSecurity, Solr, ElasticSearch, etc. These starters are pre-configured with the most commonly used library dependencies so you don’t have to search for the compatible library versions and configure them manually.

For example, the spring-boot-starter-data-jpa starter module includes all the dependencies required to use Spring Data JPA, along with Hibernate library dependencies, as Hibernate is the most commonly used JPA implementation.

Read more about starters on http://www.javaguides.net/2018/09/important-spring-boot-starters-with-examples.html

### Spring Boot Autoconfiguration
Spring Boot addresses the problem that Spring applications need complex configuration by eliminating the need to manually set up the boilerplate configuration.

Spring Boot takes an opinionated view of the application and configures various components automatically, by registering beans based on various criteria. The criteria can be:

* Availability of a particular class in a classpath
* Presence or absence of a Spring bean
* Presence of a system property
* Absence of a configuration file

For example, if you have the spring-webmvc dependency in your classpath, Spring Boot assumes you are trying to build a SpringMVC-based web application and automatically tries to register DispatcherServlet if it is not already registered.
If you have any embedded database drivers in the classpath, such as H2 or HSQL, and if you haven’t configured a DataSource bean explicitly, then Spring Boot will automatically register a DataSource bean using in-memory database settings. 

You will learn more about the autoconfiguration on 

### Elegant Configuration Management
Spring supports externalizing configurable properties using the @PropertySource configuration. Spring Boot takes it even further by using the sensible defaults and powerful type-safe property binding to bean properties. Spring Boot supports having separate configuration files for different profiles without requiring many configurations.

Read more http://www.javaguides.net/2018/09/spring-propertysource-annotation-with-example.html

### Spring Boot Actuator
Being able to get the various details of an application running in production is crucial to many applications.The Spring Boot actuator provides a wide variety of such production-ready features without requiring developers to write much code. Some of the Spring actuator features are:
* Can view the application bean configuration details
* Can view the application URL mappings, environment details, and configuration
parameter values
* Can view the registered health check metrics

Read more about Spring Boot Actuator on

### Easy-to-Use Embedded Servlet Container Support
Traditionally, while building web applications, you need to create WAR type modules and then deploy them on external servers like Tomcat, WildFly, etc. But by using Spring Boot, you can create a JAR type module and embed the servlet container in the application very easily so that the application will be a self-contained deployment unit. Also, during development, you can easily run the Spring Boot JAR type module as a Java application from the IDE or from the command-line using a build tool like Maven or Gradle.

## System Requirements
Spring Boot 2+ requires Java 8 or 9 and Spring Framework 5.1.0.RELEASE or above.

Explicit build support is provided for the following build tools:

diagram here

## Servlet Containers

Spring Boot supports the following embedded servlet containers:

diagram here

You can also deploy Spring Boot applications to any Servlet 3.1+ compatible container.

## Developing your First Spring Boot Application
