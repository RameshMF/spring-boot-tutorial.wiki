In this quick article, we will discuss Spring core annotations that are used in Spring Core Spring DI and Spring IOC. As we know Spring DI and Spring IOC are core concepts of Spring Framework. These Spring core annotations we will explore from org.springframework.beans.factory.annotation and org.springframework.context.annotation packages.

We often call these “Spring core annotations” and we’ll review them in this article.

## 15 Spring Core Annotations

1. @Autowired
1. @Bean
1. @Qualifier
1. @Required
1. @Value
1. @DependsOn
1. @Lazy
1. @Lookup
1. @Primary
1. @Scope
1. @Profile
1. @Import
1. @ImportResource
1. @PropertySource
1. @PropertySources

## Spring DI-Related Annotations
## @Autowired
We can use the @Autowired to mark a dependency which Spring is going to resolve and inject. We can use this annotation with a constructor, setter, or field injection.

Constructor Injection:
```java
@RestController
public class CustomerController {
    private CustomerService customerService;
 
    @Autowired
    public CustomerController(CustomerService customerService) {
        this.customerService = customerService;
    }
}
```
Setter Injection:
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CustomerController {
    private CustomerService customerService;
 
    @Autowired
    public void setCustomerService(CustomerService customerService) {
        this.customerService = customerService;
    }
}
```
Field Injection:
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CustomerController {
    @Autowired
    private CustomerService customerService;
}
```
For more details visit our articles about @Autowired and constructor injection.

## @Bean
* @Bean is a method-level annotation and a direct analog of the XML element <bean />. The annotation supports some of the attributes offered by, such as init-method, destroy-method, autowiring and name.

* You can use the @Bean annotation in a @Configuration-annotated or in a @Component-annotated class.

The following is a simple example of a @Bean method declaration:
```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.companyname.projectname.customer.CustomerService;
import com.companyname.projectname.order.OrderService;

@Configuration
public class Application {

    @Bean
    public CustomerService customerService() {
        return new CustomerService();
    }

    @Bean
    public OrderService orderService() {
        return new OrderService();
    }
}
```
The preceding configuration is exactly equivalent to the following Spring XML:
```xml
<beans>
        <bean id="customerService" class="com.companyname.projectname.CustomerService"/>
        <bean id="orderService" class="com.companyname.projectname.OrderService"/>
</beans>
```
Read more about @Bean annotation on http://www.javaguides.net/2018/09/spring-bean-annotation-with-example.html

## @Qualifier
This annotation helps fine-tune annotation-based autowiring. There may be scenarios when we create more than one bean of the same type and want to wire only one of them with a property. This can be controlled using @Qualifier annotation along with the @Autowired annotation.

Example: Consider EmailService and SMSService classes implements single MessageService interface.
1. Create MessageService interface for multiple message service implementations.
```java
public interface MessageService {
    public void sendMsg(String message);
}
```
Create implementations - EmailService and SMSService.
```java
public class EmailService implements MessageService{

    public void sendMsg(String message) {
         System.out.println(message);
    }
}
```
```java
public class SMSService implements MessageService{

    public void sendMsg(String message) {
         System.out.println(message);
    }
}
```
It's time to see the usage of @Qualifier annotation.
```java
public interface MessageProcessor {
    public void processMsg(String message);
}

public class MessageProcessorImpl implements MessageProcessor {

    private MessageService messageService;

    // setter based DI
    @Autowired
    @Qualifier("emailService")
    public void setMessageService(MessageService messageService) {
        this.messageService = messageService;
    }
 
    // constructor based DI
    @Autowired
    public MessageProcessorImpl(@Qualifier("emailService") MessageService messageService) {
        this.messageService = messageService;
    }
 
    public void processMsg(String message) {
        messageService.sendMsg(message);
    }
}
```
## @Required
The @Required annotation is method-level annotation and applied to the setter method of a bean.

This annotation simply indicates that the setter method must be configured to be dependency-injected with a value at configuration time.

Example : @Required on setter methods to mark dependencies that we want to populate through XML:

```java
@Required
void setColor(String color) {
    this.color = color;
}
```
```xml
<bean class="com.javaguides.spring.Car">
    <property name="color" value="green" />
</bean>
```
Otherwise, BeanInitializationException will be thrown.

## @Value
Spring @Value annotation is used to assign default values to variables and method arguments. We can read spring environment variables as well as system variables using @Value annotation.

Spring @Value annotation also supports SpEL. Let’s look at some of the examples of using @Value annotation.

We can assign a default value to a class property using @Value annotation.
```java
@Value("Default DBConfiguration")
private String defaultName;
```

@Value annotation argument can be a string only, but spring tries to convert it to the specified type. Below code will work fine and assign the boolean and integer values to the variable.
```java
@Value("true")
private boolean defaultBoolean;

@Value("10")
private int defaultInt;
```
Spring @Value – Spring Environment Property
```java
@Value("${APP_NAME_NOT_FOUND}")
private String defaultAppName;
```
When Spring environment is populated, it reads all the system environment variables and stores it as properties. So we can assign system variables too using @Value annotation.

```
@Value("${java.home}")
private String javaHome;
	
@Value("${HOME}")
private String homeDir;
```
Spring @Value – SpEL
```java
@Value("#{systemProperties['java.home']}")
private String javaHome;
```
## @DependsOn
The @DependsOn annotation can force Spring IoC container to initialize one or more beans before the bean which is annotated by @DependsOn annotation.

The @DependsOn annotation may be used on any class directly or indirectly annotated with @Component or on methods annotated with @Bean.

Example: Let's create FirstBean and SecondBean classes. In this example, the SecondBean is initialized before bean FirstBean.
```java
public class FirstBean {

    @Autowired
    private SecondBean secondBean;
}

public class SecondBean {
    public SecondBean() {
        System.out.println("SecondBean Initialized via Constuctor");
    }
}
```
Declare the above beans in java based configuration class.
```java
@Configuration
public class AppConfig {

    @Bean("firstBean")
    @DependsOn(value = {
        "secondBean"
    })
    public FirstBean firstBean() {
        return new FirstBean();
    }

    @Bean("secondBean")
    public SecondBean secondBean() {
        return new SecondBean();
    }
}
```
Read more about @DependsOn annotation on http://www.javaguides.net/2018/10/spring-dependson-annotation-example.html
## @Lazy
By default, the Spring IoC container creates and initializes all singleton beans at time of application startup. We can prevent this pre-initialization of a singleton bean by using the @Lazy annotation.

The @Lazy annotation may be used on any class directly or indirectly annotated with @Component or on methods annotated with @Bean.

Example: Consider we have below two beans - FirstBean and SecondBean. In this example, we will explicitly load FirstBean using @Lazy annotation.
```java
public class FirstBean {
    public void test() {
        System.out.println("Method of FirstBean Class");
    }
}
```
```java
public class SecondBean {
    public void test() {
        System.out.println("Method of SecondBean Class");
    }
}
```
Declare the above beans in java based configuration class.
```java
@Configuration
public class AppConfig {

    @Lazy(value = true)
    @Bean
    public FirstBean firstBean() {
        return new FirstBean();
    }

    @Bean
    public SecondBean secondBean() {
        return new SecondBean();
    }
}
```
As we can see, bean secondBean is initialized by Spring container while bean firstBean is initialized explicitly.

Read more about @Lazy annotation with complete example on http://www.javaguides.net/2018/10/spring-lazy-annotation-example.html

## @Lookup
A method annotated with @Lookup tells Spring to return an instance of the method’s return type when we invoke it.

Detailed information about the annotation can be found in https://www.baeldung.com/spring-lookup.
## @Primary
We use @Primary to give higher preference to a bean when there are multiple beans of the same type.
```java
@Component
@Primary
class Car implements Vehicle {}
 
@Component
class Bike implements Vehicle {}
 
@Component
class Driver {
    @Autowired
    Vehicle vehicle;
}
 
@Component
class Biker {
    @Autowired
    @Qualifier("bike")
    Vehicle vehicle;
}
```
## @Scope
We use @Scope to define the scope of a @Component class or a @Bean definition. It can be either singleton, prototype, request, session, globalSession or some custom scope.

For example:
```java
@Component
@Scope(value = ConfigurableBeanFactory.SCOPE_SINGLETON)
public class TwitterMessageService implements MessageService {
}

@Component
@Scope(value = ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class TwitterMessageService implements MessageService {
}
```

## @Profile
If we want Spring to use a @Component class or a @Bean method only when a specific profile is active, we can mark it with @Profile. We can configure the name of the profile with the value argument of the annotation:
```java
@Component
@Profile("sportDay")
class Bike implements Vehicle {}
```
You can read more about profiles in this https://www.baeldung.com/spring-profiles.
## @Import
The @Import annotation indicates one or more @Configuration classes to import.
For example: In Java-based configuration, Spring provides the @Import annotation which allows for loading @Bean definitions from another configuration class.
```java
@Configuration
public class ConfigA {

    @Bean
    public A a() {
        return new A();
    }
}

@Configuration
@Import(ConfigA.class)
public class ConfigB {

    @Bean
    public B b() {
        return new B();
    }
}
```
Now, rather than needing to specify both ConfigA class and ConfigB class when instantiating the context, only ConfigB needs to be supplied explicitly.

Read more about @Import annotation on http://www.javaguides.net/2018/09/spring-import-annotation-with-example.html
## @ImportResource
Spring provides a @ImportResource annotation is used to load beans from an applicationContext.xml file into an Application Context.
For example: Consider we have applicationContext.xml spring bean configuration XML file on classpath.
```java
@Configuration
@ImportResource({"classpath*:applicationContext.xml"})
public class XmlConfiguration {
}
```
Read more about this annotation with complete example on http://www.javaguides.net/2018/09/spring-importresource-annotation-example.html
## @PropertySource
The @PropertySource annotation provides a convenient and declarative mechanism for adding a PropertySource to Spring’s Environment. To be used in conjunction with @Configuration classes.

For example: In this example, we are reading database configuration from file config.properties file and set these property values to DataSourceConfig class using Environment.
```java
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.PropertySource;
import org.springframework.core.env.Environment;

@Configuration
@PropertySource("classpath:config.properties")
public class ProperySourceDemo implements InitializingBean {

    @Autowired
    Environment env;

    @Override
    public void afterPropertiesSet() throws Exception {
        setDatabaseConfig();
    }

    private void setDatabaseConfig() {
        DataSourceConfig config = new DataSourceConfig();
        config.setDriver(env.getProperty("jdbc.driver"));
        config.setUrl(env.getProperty("jdbc.url"));
        config.setUsername(env.getProperty("jdbc.username"));
        config.setPassword(env.getProperty("jdbc.password"));
        System.out.println(config.toString());
    }
}
```
## @PropertySources
We can use this annotation to specify multiple @PropertySource configurations:
```java
 @PropertySources({
  @PropertySource("classpath:config.properties"),
  @PropertySource("classpath:db.properties")
 })
 public class AppConfig {
  //...
 }
```
Read more about this annotation on http://www.javaguides.net/2018/09/spring-propertysource-annotation-with-example.html
