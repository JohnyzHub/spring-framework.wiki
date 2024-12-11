This page contains all the important notes related to Spring framework, for my quick reference.

## Inversion of Control(IoC):
IoC is a design principle in software programming that aims to decouple the components of a system by inverting the flow of control. Traditionally, in a procedural programming model, the application code controls the flow of the program. In contrast, with IoC, the control flow is inverted—an external entity (often a framework or the runtime environment) takes over the responsibility of calling and managing the components.

Some key benefits of using IoC include:

* Reduced coupling between components
* Improved modularity and testability
* Easier maintenance and updates
* Ability to swap implementations without changing dependent code

**Implementation Techniques**
There are several ways to implement IoC:

* **Dependency Injection** - Passing dependencies into a class constructor
* **Service Locator** - Using a central registry to obtain services
* **Event-driven programming** - Registering callbacks for events
* **Template Method pattern** - Deferring some steps to subclasses

Dependency Injection and Service Locator are the most common approaches used in modern frameworks.

refer this weblink to understand the service locator pattern in detail. [service-locator-pattern](https://www.baeldung.com/java-service-locator-pattern)

Spring Framework provides built-in support for the Service Locator pattern through its ApplicationContext interface.


The **detailed steps** involved in initializing a java bean
* **Configure the Spring container**: In the Spring configuration file (XML or Java-based configuration), specify the component scan base package to let Spring know where to find the annotated beans. This can be done using the <context:component-scan> element in XML configuration or by using the @ComponentScan annotation in Java-based configuration.

          // Configure the Spring container (XML configuration)
          <context:component-scan base-package="com.example"/>
* **Declare the class as a Spring Bean**: Annotate the class with the appropriate annotation to declare it as a Spring Bean. 
<br>In Spring, commonly used annotations are @Component, @Service, @Repository, or @Controller. Choose the appropriate annotation based on the role of the bean. Other option is to declare the complete definition of bean in xml file

* Spring populates all of the properties as specified in the bean definition (DI).
* If the bean implements BeanNameAware interface, spring passes the bean’s id to setBeanName() method.
* If Bean implements BeanFactoryAware interface, spring passes the beanfactory to setBeanFactory() method.
* If there are any bean BeanPostProcessors associated with the bean, Spring calls postProcesserBeforeInitialization() method.
* If the bean implements IntializingBean, its afterPropertySet() method is called. If the bean has init method
declaration, the specified initialization method is called.
* If there are any BeanPostProcessors associated with the bean, their postProcessAfterInitialization() methods
will be called.
* If the bean implements DisposableBean, it will call the destroy() method.

## **Popular Annotations:**

**@Configuration**: When spring container encounters an class with this annotation, it looks for bean instance definitions in the class which are java methods those are decorated with @Bean annotation.

**@Bean**: This annotation is used to explicitly define a method as a bean definition method. It is typically used in Java-based configuration to declare beans within a configuration class. Example code is shown below:

        @Configuration
        public class AppConfig {
    
           @Bean
           public MyBean myBean() {
               return new MyBean();
           }
    
           @Bean(name = "otherBean")
           public OtherBean otherBean() {
               return new OtherBean(myBean());
           }
        }


**Stereo type annotation**: a stereotype annotation is a specialized annotation that marks a class with a particular role or purpose in the application. These annotations help the framework identify and manage components more effectively.
<br>the below picture shows the most popular stereotype annotations, from spring package structure:

![image](https://github.com/user-attachments/assets/e51a56d9-36fd-44be-b280-93827895f503)


**@Component**: This annotation is used to declare a class as a Spring bean. Spring will automatically detect and instantiate the classes with this annotation during the component scan. It serves as a generic stereotype annotation.

**@Service**: This annotation is a specialization of @Component and is typically used to annotate classes that handle business logic or perform specific services. It is commonly used in the service layer of an application.

**@Repository**: This annotation is also a specialization of @Component, and it is used to indicate that a class is responsible for database operations, such as data access and persistence. It is commonly used in the DAO (Data Access Object) layer.

**component vs service vs repository:**
So, what is the difference between component, service and repository annotations?
<br>There is no significance difference between component and service annotations as of now. Service annotation is an alias for component. However, the service annotation may contain some special feature in future releases.
<br>The repository annotation does something special in addition to what component annotation provides. Spring lets exception translation be applied transparently through the @Repository annotation. Check the below code,
 
        @Repository
        public class ProductDaoImpl implements ProductDao {
	    // class body here...
        }

        <beans>
	    <!-- Exception translation bean post processor -->
	    <bean class="org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor"/>
	    <bean id="myProductDao" class="product.ProductDaoImpl"/>
        </beans>

The postprocessor automatically looks for all exception translators (implementations of the PersistenceExceptionTranslator interface) and advises all beans marked with the @Repository annotation so that the discovered translators can intercept and apply the appropriate translation on the thrown exceptions. 
<br>Translates native resource exceptions to Spring's [DataAccessException](https://docs.spring.io/spring-framework/docs/3.0.6.RELEASE_to_3.1.0.BUILD-SNAPSHOT/3.0.6.RELEASE/org/springframework/dao/DataAccessException.html) hierarchy. Autodetects beans that implement the [PersistenceExceptionTranslator](https://docs.spring.io/spring-framework/docs/3.0.6.RELEASE_to_3.1.0.BUILD-SNAPSHOT/3.0.6.RELEASE/org/springframework/dao/support/PersistenceExceptionTranslator.html) interface, which are subsequently asked to translate candidate exceptions.

Key Points to Consider:
* The PersistenceExceptionTranslationPostProcessor needs to be explicitly configured in XML configuration
* Use @Repository annotation on your repository interfaces.
* Ensure proper configuration of data source, entity manager factory, and transaction manager.

please refer this weblink for more details: [orm-exception-translation](https://docs.spring.io/spring-framework/reference/data-access/orm/general.html#orm-exception-translation)

**@Autowired**: This annotation provides more fine-grained control over where and how autowiring should be accomplished. It can be used to autowire bean on the setter method, on the constructor, on a property or on methods with arbitrary names and/or multiple arguments.

**@Primary**: If there are multiple beans eligible to be autowired for a dependency injection, the bean annotated with primary takes precedence.

**@Qualifier**: If there are multiple beans eligible to be autowired, the bean that matches the qualifier will be injected.

**Primary vs Qualifier**:
If there is a ambiguity in the autowired bean to decide which bean should be injected, if the qualifier is specified, the bean matches the qualifier takes the precedence otherwise the bean annotated with primary becomes the default choice.

**@Scope**: The default scope of a bean in spring IOC container is singleton. The other available scopes are prototype, request, session, application and websocket.

**@Controller**: This annotation is used to mark a class as a controller component in the MVC architecture. It handles the http request-response cycle and is primarily used in web applications. It works in conjunction with @RequestMapping to map requests to specific methods.

**@RequestMapping**: This annotation is used to map web requests onto specific handler methods in the controller class.

**@ResponseBody**: This is used to indicate that the return value of a controller method should be directly written to the HTTP response body

```
@Controller
@RequestMapping("books")
public class SimpleBookController {
    @GetMapping("/{id}", produces = "application/json")
    public @ResponseBody Book getBook(@PathVariable int id) {
        return findBookById(id);
    }
}
```

**@RestController**: This annotation is added to increase the support for REST API development. Instead of returning HTML(like in controller), this annotation supports xml and json data types. This annotation bundles the @ResponseBody annotation automatically, resulting concise code.

```
@RestController
@RequestMapping("books-rest")
public class SimpleBookRestController {
    @GetMapping("/{id}", produces = "application/json")
    public Book getBook(@PathVariable int id) {
        return findBookById(id);
    }
}
```

refer this weblink for detailed explanation: [spring-controller-vs-restcontroller](https://www.baeldung.com/spring-controller-vs-restcontroller)

**@ComponentScan**: this annotation configures component scanning directives for use with @Configuration classes. this annotation provides support parallel with Spring XML's <context:component-scan> element.

**@ConfigurationPropertie**: is used to bind external properties from configuration file to a Java bean. 
<br>this weblink has various code examples related to this annotation, [configuration-properties-examples](https://mkyong.com/spring-boot/spring-boot-configurationproperties-example/)

**ResponseStatusException**: This is a class for the exception handling mechanism introduced in Spring 5. we can create an instance of it providing an HttpStatus and optionally a reason and a cause. refer this link for an in depth explanation: [exception-handling](https://www.baeldung.com/exception-handling-for-rest-with-spring)