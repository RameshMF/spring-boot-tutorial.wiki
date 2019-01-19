In this quick article, we will discuss the importance of SpringBootServletInitializer class in Spring boot.
This SpringBootServletInitializer class belongs https://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/web/servlet/support/package-summary.html package

## SpringBootServletInitializer Class
SpringBootServletInitializer class is an extension of WebApplicationInitializer which runs a SpringApplication from a traditional WAR archive deployed on a web container. This class binds Servlet, Filter and ServletContextInitializer beans from the application context to the server.

Extending the SpringBootServletInitializer class also allows us to configure our application when it’s run by the servlet container, by overriding the configure() method.

## SpringBootServletInitializer Class Methods
* protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) - Configure the application.
* protected WebApplicationContext	createRootApplicationContext(ServletContext servletContext) 
* protected SpringApplicationBuilder	createSpringApplicationBuilder() - Returns the SpringApplicationBuilder that is used to configure and create the SpringApplication.
* void	onStartup(ServletContext servletContext)
* protected WebApplicationContext	run(SpringApplication application) - Called to run a fully configured SpringApplication.
* protected void	setRegisterErrorPageFilter(boolean registerErrorPageFilter) - Set if the ErrorPageFilter should be registered.

## SpringBootServletInitializer Class Usage (Example)

In order to create a deployable war file and deploy on external tomcat, let's consider we have Application or Main class which extends the SpringBootServletInitializer and overrides the configure() method. That method uses SpringApplicationBuilder to simply register our class as a configuration class of the application:
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;

@SpringBootApplication
public class Springboot2WebappJspApplication extends SpringBootServletInitializer{

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(Springboot2WebappJspApplication.class);
    }
 
    public static void main(String[] args) {
        SpringApplication.run(Springboot2WebappJspApplication.class, args);
    }
}
```
If it is a maven project and to create a war file using the following command:
```
mvn clean install
```
Once maven builds success then WAR file is generated under a target folder. Just copy war file to external tomcat webapps folder and start the tomcat server.

If we want to package it as a JAR file, then we’ll need to add the same logic to the main() method so that the embedded container can pick it up as well.

Note that a WebApplicationInitializer interface(SpringBootServletInitializer implementation) is only needed if you are building a war file and deploying it. If you prefer to run an embedded web server then you won't need this at all.

Let's develop complete step by step Spring Boot 2 Web application, generate a WAR file and deploy on external Tomcat server at http://www.javaguides.net/2018/09/spring-boot-deploy-war-file-to-external-tomcat.html

## Reference
https://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/web/servlet/support/package-summary.html
