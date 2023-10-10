This page contains all the important notes related to Spring framework, for my quick reference.

The **detailed steps** involved in initializing a java bean
* **Configure the Spring container**: In the Spring configuration file (XML or Java-based configuration), specify the component scan base package to let Spring know where to find the annotated beans. This can be done using the <context:component-scan> element in XML configuration or by using the @ComponentScan annotation in Java-based configuration.

          `// Configure the Spring container (XML configuration)
           <context:component-scan base-package="com.example"/>`

* **Declare the class as a Spring Bean**: Annotate the class with the appropriate annotation to declare it as a Spring Bean. 
<br>In Spring, commonly used annotations are @Component, @Service, @Repository, or @Controller. Choose the appropriate annotation based on the role of the bean. Other option is to declare the complete definition of bean in xml file

* Spring populates all of the properties as specified in the bean definition (DI).
* If the bean implements BeanNameAware interface, spring passes the bean’s id to setBeanName() method.
* If Bean implements BeanFactoryAware interface, spring passes the beanfactory to setBeanFactory() method.
* If there are any bean BeanPostProcessors associated with the bean, Spring calls postProcesserBeforeInitial
ization() method.
* If the bean implements IntializingBean, its afterPropertySet() method is called. If the bean has init method
declaration, the specified initialization method is called.
* If there are any BeanPostProcessors associated with the bean, their postProcessAfterInitialization() methods
will be called.
* If the bean implements DisposableBean, it will call the destroy() method.


          `