SWE2040 Programming with Networks and Frameworks 

WEEK 6: JavaFX 

## Introduction 

 The JavaFX platform provides two complementary ways for creating a UI 

 JavaFX provides a **Programmatic** and a **Declarative** way to create a UI 

- The programmatic approach is a convenient way for Java developers who are used to writing code to leverage APIs 

- The declarative approach is convenient for designers who often use graphical tools to declare the UI 

## Introduction (2) 

 The JavaFX platform defines **FXML** , which is an XML-based markup language 

 FXML is used to declaratively describe a UI 

 Furthermore, a graphical tool called **SceneBuilder** is made available by a company called Gluon 

 SceneBuilder is capable of working with FXML files 

## Hello World Tutorial 

- We shall be using NetBeans to create our JavaFX application 

- 1) Create a new Java project as a Gradle project 

- **2) File** > **New Project** > **Java with Gradle** 

- 3) Click **Next** to proceed to the next screen 4) Click **finish** 

## Hello World Tutorial (2) 

 

### Open the **build.gradle** file, and add the following lines of code 

- 8 plugins { 

- // Apply the application plugin to add support for building 

- 10 id'application' 11 id 'org.openjfx.javafxplugin' version '0.1.0' 12 } 13 

- 14 15 repositories { 

   - // Use Maven Central for resolving dependencies. 

- 16 mavenCentral() 

17 18 19 20 21 **2** 23 

- javafx { 

version = "21" 

modules = [ 'javafx.controls', 'javafx.fxml' ] 

## Programmatic Hello World 

 We are now going to create our first JavaFX programmatically 1) Open the **App.java** file 

2) Enter the code shown in the next slide to the App.java file 3) Then **run** the application 

## App.java 

11 



<!-- Start of picture text -->
12 public class App extends Application {<br>13<br>14 @Override<br>日 public void start(Stage stage) {<br>16 String javaVersion = System.getProperty("java.version");<br>17 String javafxVersion = System.getProperty("javafx.version");<br>18 : +    r o n  +    Xr   = I<br>19 Scene scene = new Scene(new StackPane(1), 640, 480);<br>20 stage.setScene(scene);<br>21 stage.show();<br>}<br>白 public static void main(String[] args) {<br>22 23 4 5<br>launch();<br>26 }<br>27<br>一<br>28<br>29<br><!-- End of picture text -->

## Declarative Hello World 

 We are now going to modify our JavaFX application so that we can create the UI declaratively 

- To do this we shall use FXML and SceneBuilder 

- Download and install SceneBuilder from the following site: 

- <u>https://gluonhq.com/products/scene-builder/</u> 

 Once installed, you can link SceneBuilder to Netbeans by clicking on the following in Netbeans 

- **Tools** > **Options** > Java > JavaFX 

## Declarative Hello World (2) 

- 1) In NetBeans, locate the **Resources** folder in your project 

- 2) Right click on Resources and select **New** > Java Package … 

- 3) Name the new package the same name as the package that contains your App.java file 

- 4) Right click on **yourpackage** and select **New** > **Empty File …** 

- 5) Name the new file **MyUI.fxml** 

- 6) Open MyUI.fxml using **SceneBuilder** 

## Scene Builder 

1) From the **containers** in SceneBuilder, drag and drop a **BorderPane** onto the canvas 

2) From the **controls** , drag and drop a **Label** into the BorderPane 

- 3) Change the text of the Label to “Hello World” 

4) And then save the file 

5) Go back to NetBeans and right click on MyUI.fxml and select **Make Controller** 

## FXML Controller 

1) The Make Controller should create a file called **MyUIController.java** 

- 2) Drag this file from where it is and move it so that it is together with the **App.java** file, and then **refactor** 

- 3) This should produce a structure similar to the image shown in the next slide 

## FXML and Controller 

src I-- main I-- java I-- yourpackage I-- MyUIController.java resources I-- yourpackage I-- MyUI.fxml 

## Loading the FXML 

 

To load the FXML, type the code shown in the next slide inside the **App.java** file 

 And then run the application 

## App.java 

public class App extends Application { 

15 16 17 曰 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 

@0verride public void start(Stage stage) throws IoException { // Load the FXML file 

- Parent root = loader.load(); 

- // Set the FXML content in the Scene Scene scene = new Scene(root, 640, 480); 

// Set the stage title stage.setTitle("My JavaFX Application"); 

// Set the scene in the stage stage.setScene(scene); 

- // Show the stage stage.show(); 

34 35 36 37 38 39 40 } 

} 

public static void main(String[] args) { launch(); } 

SWE2040 Programming with Networks and Frameworks 

WEEK 8: JavaFX Lab Exercises 

## Lab Exercise 1 

 

Create a JavaFX application that allows a user to log in using the username "Admin" and password "Admin." When the user enters the correct credentials, they should be redirected to another screen representing the system's dashboard. While on the dashboard, the user should have the option to log out, which should return them to the login screen. 

## Lab Exercise 2 

 

Enhance Lab Exercise 1 so that the password is not stored in plain text within the code. 

SWE2040 Programming with Networks and Frameworks 

WEEK 9: Enterprise Applications & Spring Boot 

## Enterprise Applications 

 An enterprise application is a large-scale software solution designed to address the needs of an organization 

- The organization is typically a business or government entity 

- Enterprise applications are complex, scalable, and often serve multiple functions within an organization 

- They are crucial for supporting and automating various business processes, facilitating communication and collaboration, managing data, and enabling decision-making at different levels 

## Enterprise Application Characteristics 

 **Scalability** : Enterprise applications are designed to handle large volumes of data, transactions, and users. 

 **Complexity** : Due to the diverse and intricate nature of organizational processes, enterprise applications tend to be complex. They often involve numerous modules, components, and integrations to cover various business functions. 

 **Integration** : Enterprise applications need to integrate seamlessly with existing systems and technologies within an organization. They often interface with databases, external services, legacy systems, and other applications to ensure a cohesive IT landscape. 

## Enterprise Application Characteristics (2) 

 **Security** : Security is a top priority for enterprise applications, as they deal with sensitive business data and often involve transactions with financial implications. Robust security measures, including authentication, authorization, and data encryption, are essential components. 

 **Reliability and Availability** : Enterprise applications must be highly reliable and available. Downtime or disruptions can have significant consequences for business operations. Therefore, these applications often employ redundancy, failover mechanisms, and other strategies to ensure continuous availability. 

 

Enterprise Application Characteristics (3) **Customization and Flexibility** : Organizations have unique business processes and requirements. Enterprise applications should allow for customization to adapt to specific needs while still providing a standardized and cohesive platform. 

 **User Interface (UI) and User Experience (UX)** : While the backend of enterprise applications is critical for data processing and business logic, the front-end (UI/UX) is crucial for user interaction. A well-designed user interface enhances user productivity and satisfaction. 

## Enterprise Application Characteristics (4) 

 

**Business Process Automation** : Enterprise applications often involve the automation of various business processes, reducing manual effort and improving efficiency. Workflow management, task automation, and business rules engines are common features. 

## Enterprise Application Examples 

 

**Enterprise Resource Planning (ERP) Systems** : Manage and integrate core business processes, including finance, human resources, supply chain, and manufacturing. 

 **Customer Relationship Management (CRM) Systems** : Help organizations manage interactions with customers, including sales, marketing, and customer support. 

 **Business Intelligence (BI) Systems** : Analyze and visualize data to support decision-making processes within an organization. 

 **Supply Chain Management Systems** : Optimize and manage the flow of products and services from suppliers to customers. 

## Enterprise Application Examples (2) 

 **Human Resource Management Systems (HRMS)** : Automate HR processes, including employee management, payroll, and benefits administration. 

 **Content Management Systems (CMS)** : Facilitate the creation, storage, and management of digital content within an organization. 

## Java Enterprise Edition (Java EE) 

- Java EE, now known as Jakarta EE, is a set of specifications 

- This set of specifications extends the Java SE (Standard Edition) with specifications for enterprise features, such as distributed computing and web services 

- While the landscape of enterprise Java has evolved, the overall benefits provided by the enterprise Java ecosystem remain relevant 

- Below are some of the key benefits of Java EE: 

## Java EE Benefits 

 

**Platform Independence** : Java EE applications can run on any system with a compatible Java Virtual Machine (JVM). This "write once, run anywhere" philosophy is a fundamental advantage of Java technology. 

 **Component-Based Development** : Java EE promotes a component-based development model. Enterprise applications can be built by assembling reusable and standardized components 

 **Scalability** : Java EE applications can scale horizontally and vertically to meet the demands of enterprise-level systems. The platform provides mechanisms for load balancing, clustering, and other scalability features, making it suitable for large and complex applications. 

## Java EE Benefits (2) 

 **Security** : Java EE incorporates a robust security model. It includes features such as declarative security, authentication, and authorization mechanisms.  **Transaction Management** : Java EE supports distributed transaction management, allowing applications to maintain data consistency across multiple resources, such as databases or message queues. 

 

 **Integration and Interoperability** : Java EE provides a set of APIs and specifications for integrating enterprise applications. This includes support for web services (JAX-RS, JAX-WS), messaging (Java Message Service - JMS), and other integration technologies. It promotes interoperability between different components and systems. 

## Java EE Benefits (3) 

 

 

**Java Persistence API (JPA)** : Java EE includes JPA, a standardized API for object-relational mapping (ORM). This allows developers to interact with databases using a consistent and standardized approach, simplifying database access and reducing the amount of boilerplate code. 

**Community and Ecosystem** : Java EE has a large and active community of developers, and it is supported by various vendors. The transition to Jakarta EE continues to build on this community support, ensuring the longevity and evolution of enterprise Java technologies. 

## Java EE Specifactions 

 

**Enterprise JavaBeans (EJB)** : EJB is a component architecture for the development and deployment of scalable, distributed, and transactional enterprise applications. It simplifies the development of business logic components. 

 **Java API for WebSocket (WebSocket)** : WebSocket provides a standard for two-way communication between a client and a server over a single, longlived connection, enabling real-time, bidirectional communication. 

 **Java API for JSON Processing (JSON-P)** : JSON-P provides a standard API for parsing and generating JSON (JavaScript Object Notation) data, facilitating the exchange of data between applications. 

## Java EE Specifactions (2) 

 **Java API for RESTful Web Services (JAX-RS)** : JAX-RS is a set of APIs for building RESTful web services. It simplifies the development of web services that follow the principles of Representational State Transfer (REST). 

 **Java API for XML Web Services (JAX-WS)** : JAX-WS provides a set of APIs for building XML-based web services. It supports SOAP (Simple Object Access Protocol) and enables the development of interoperable and distributed applications. 

 **Java Message Service (JMS)** : JMS is an API for building messaging-based applications. It enables communication between different components or systems through the exchange of messages. 

## Java EE Specifactions (3) 

 

**Java Transaction API (JTA)** : JTA provides a standard interface for managing distributed transactions across multiple resources. It ensures data consistency and integrity in enterprise applications. 

 **Java Persistence API (JPA)** : JPA is a specification for object-relational mapping in Java. It simplifies the interaction with relational databases by providing a standard way to map Java objects to database tables. 

 **Java Naming and Directory Interface (JNDI)** : JNDI provides a naming and directory service for Java applications. It allows components to locate and interact with other components and services in a distributed environment. 

## Java EE Specifactions (4) 

 

**Java EE Connector Architecture (JCA)** : JCA provides a standard architecture for integrating enterprise information systems with Java EE applications. It defines a framework for connecting to heterogeneous enterprise systems. 

 **JavaServer Faces (JSF)** : JSF is a Java web application framework for building component-based user interfaces. It simplifies the development of web applications with reusable UI components. 

 **Servlet API** : Servlets are Java classes that extend the functionality of a web server to process web requests. The Servlet API is a fundamental part of Java EE for building dynamic web applications. 

## Java EE Application Servers 

 Java EE application servers are software platforms that provide a runtime environment for deploying, managing, and executing enterprise-level Java applications 

- These servers implement the specifications defined by Java EE 

- They serve as a foundation for developing and deploying scalable, distributed, and transactional Java enterprise applications 

 Examples include: 

## Application Server Examples 

 **Apache TomEE** : An open-source Java EE certified application server built on top of Apache Tomcat, integrating additional Java EE features. 

 **WildFly (formerly JBoss)** : An open-source Java EE application server developed by Red Hat. It is known for its lightweight nature and fast startup times. 

 

**GlassFish** : An open-source Java EE application server developed by the Eclipse Foundation. It was originally developed by Sun Microsystems and later contributed to the Eclipse community. 

## Application Server Examples (2) 

 **IBM WebSphere Application Server** : A commercial application server developed by IBM, supporting Java EE specification. 

 **Oracle WebLogic Server** : A commercial application server developed by Oracle, known for its robust features and support for Java EE specification. 

## The Spring Framework 

 The Spring Framework is an alternative approach to building enterprise-level Java applications 

- The Spring Framework is a comprehensive and widely used open-source framework developed by Pivotal Software (now part of Vmware) 

- Spring provides a cohesive, modular, and flexible infrastructure for developing Java applications 

- Key features and components of the Spring Framework include: 

## Spring Features 

 

**Inversion of Control (IoC) / Dependency Injection (DI)** : One of the core principles of Spring is Inversion of Control, where the framework manages the creation and injection of application components. 

 Dependency Injection, a key aspect of IoC, allows developers to write components without worrying about how to obtain their dependencies. 

 **Aspect-Oriented Programming (AOP)** : Spring provides support for AspectOriented Programming, allowing developers to separate cross-cutting concerns, such as logging, security, and transaction management, from the main business logic. AOP enhances modularity and maintainability. 

## Spring Features (2) 

 **Data Access** : Spring simplifies database access through the integration of the Spring JDBC and Object-Relational Mapping (ORM) modules. It supports various data sources and provides templates and utilities for working with databases.  **Transaction Management** : Spring offers a declarative and programmatic approach to managing transactions in Java applications. It supports both local and distributed transactions and can be integrated with various transaction managers. 

 **Model-View-Controller (MVC)** : The Spring MVC framework provides a flexible and robust model-view-controller architecture for building web applications. It supports the development of RESTful APIs and traditional web applications. 

## Spring Features (3) 

 

**Security** : Spring Security is a module that provides comprehensive security services for Java EE-based enterprise software. It covers aspects such as authentication, authorization, and protection against common security vulnerabilities. 

 **Spring Boot** : Spring Boot is an extension of the Spring framework that simplifies the process of building production-ready, standalone Spring-based applications. It includes conventions for rapid development, opinionated defaults, and a set of pre-built templates. 

## Spring Features (4) 

 **Spring Cloud** : Spring Cloud is a set of tools and frameworks for building cloud-native applications. It provides solutions for distributed configuration, service discovery, load balancing, and more. 

 **Integration** : Spring Integration facilitates the development of message-driven and event-driven architectures. It supports the integration of disparate systems and components in a modular and extensible manner. 

## Spring Features (5) 

 **Testing Support** : Spring offers a testing framework that simplifies unit testing and integration testing of Spring components. 

 It provides features for mocking, transaction management, and test-driven development 

## Spring and JEE Relationship 

 **Complementary Usage** : While Java EE and Spring Framework started as alternatives, developers often use them together.  For example, Spring applications can run on Java EE application servers, and Spring Boot simplifies the development of standalone Java applications without requiring a full Java EE container. 

## Spring and JEE Relationship (2) 

 **Standards vs. Innovation** : Jakarta EE continues to focus on industry standards, while the Spring Framework has been recognized for innovation and flexibility. 

 Developers may choose between them based on their preferences and project requirements. 

## Spring Boot 

 Spring Boot was created to simplify the development of Javabased enterprise applications 

 The motivation behind its creation can be understood in the context of the broader Spring Framework 

 While the Spring Framework provides extensive functionality and features for developing robust and scalable applications, setting up a Spring project and configuring various components could be a complex and time-consuming task 

## Spring Boot (2) 

 Developers often had to deal with a significant amount of boilerplate code and configuration 

 Spring Boot aimed to address these challenges by providing a convention-over-configuration approach 

 The main motivations for creating Spring Boot include: 

## Spring Boot Motivation 

 **Simplified Configuration** : Spring Boot reduces the need for extensive XML configuration that was prevalent in traditional Spring applications. It embraces sensible defaults and allows developers to override configurations only when needed.  **Rapid Development** : Spring Boot focuses on getting developers up and running quickly. It comes with a set of pre-built templates, starters, and auto-configurations that simplify common development tasks. This enables developers to build applications with minimal effort and concentrate more on business logic. 

## Spring Boot Motivation (2) 

 **Embedded Servers** : Spring Boot includes support for embedded servers like Tomcat, Jetty, and Undertow. This means that developers can package their applications as standalone JAR files with an embedded server, making it easy to deploy and run applications without the need for an external server installation. 

 **Microservices Architecture** : With the rise of microservices architecture, Spring Boot is well-suited for building microservices. It provides features like service discovery, circuit breakers, and distributed tracing to simplify the development of microservices-based applications. 

## Spring Boot Motivation (3) 

 **Opinionated Defaults** : Spring Boot is opinionated in the sense that it provides sensible defaults for various configurations.  However, it also allows developers to override these defaults when necessary. 

 This strikes a balance between convention and customization. 

## Spring Boot Tutorial 

1) Navigate to https://start.spring.io. This sets up your app. 

- 2) Use all the default selections. 

- 3) Click **Dependencies** and select **Spring Web** . 

- 4) Click **Generate** . 

- 5) Download the resulting ZIP file. 

- 6) Import this ZIP file from NetBeans. 

- 7) Add a HelloController class to your project. 

## HelloController.java 

|34567<br>8<br>10<br>**1**12 13 14 5 16|白<br> <br>白|package com.example.demo;<br>import org.springframework.web.bind.annotation.GetMapping;<br>import org.springframework.web.bind.annotation.RestController;<br>@RestController<br>public class HelloController {<br>@GetMapping("/")<br>public String index() {<br>return "Greetings from Spring Boot!";<br>}|
|---|---|---|



## Run the Application 

 You can run the application from NetBeans OR 

 You can run the application from a terminal, using the following command 

 ./gradlew bootRun 

 Once the application has started, open your browser and enter the following URL 

 <u>http://localhost:8080</u> 

## Lab Exercise 

 Modify the app you have just created so that instead of printing on the browser “Greetings from Spring Boot!”, it may print the following details about the server:  Java Version 

 Java Vendor 

 Operating System Name 

 Operating System Architecture 

 Operating System Version 

 Available Processors 

Week 10: Web Services <mark>1</mark> SWE2040 

# Introduction 



<!-- Start of picture text -->
Company D<br>Payment<br>Gateway<br>Company B<br>Company A Company C<br>Warehouse 4<br>E-commerce Logistics /<br>Platform ManagementSystem Shipping System<br><!-- End of picture text -->

Introduction  With the advent of the internet, there has always been a drive to collaborate and share resources  Work could be done more effectively through collaborating with others  This often involved the sharing or interaction of various software products  There was need for distributed computing<sup><mark>1</mark></sup> geographic locations to interact in a standardized way 

 However, one of the biggest challenges of distributed computing was how to get software components located in different 

Distributed Computing  A number of technologies were created to try and meet this need: 1)CORBA (OMG) 2)DCOM (Microsoft) 3)Java RMI (Sun Microsystems) <mark>1</mark> 4)Web Services (W3C) 

CORBA  Stands for the Common Object Request Broker Architecture (CORBA)  It is a standard defined by the Object Management Group (OMG)  It is a distributed object paradigm that enables collaboration between systems on different operating systems, programming languages, and computing hardware<sup><mark>1</mark></sup> use the CORBA do not have to be object-oriented 

 It uses an object-oriented model although the systems that 

- CORBA (2)  While the CORBA standard was very promising, a number of issues were encountered 

- The biggest of which was poor implementation of the standard 

- Also, there was quite a bit of politics brought about by competing vendors, who tried to steer the standard in a particular direction 

- <mark>1</mark>  The standard was also a bit too complex 

DCOM  Stands for Distributed Component Object Model  It is a proprietary Microsoft technology for communication between software components on networked computers  DCOM was a major competitor to CORBA  Proponents of both of these technologies saw them as one day becoming the model for code and service-reuse over the Internet  However, both these technologies faced crippling<sup><mark>1</mark></sup> difficulties when working with Internet firewalls 

Java RMI  Stands for Remote Method Invocation  It is an API that provides a mechanism to create distributed applications in java  The RMI allows a Java object to invoke methods on remote Java objects running in different JVMs  RMI’s design was later enhanced to accommodate CORBA<sup><mark>1</mark></sup> remote non Java objects 

 This now meant that Java objects could interact with 

# Web Services 

 A Web Service is a standards-based, language-agnostic software entity, that accepts specially formatted requests from other software entities on remote machines via vendor and transport neutral communication protocols, producing application specific responses 

 Simply put, a web service is an API that facilitates standardsbased application-to-application communication 

- Unlike, CORBA, DCOM, or RMI which rely on binary messaging - which makes it harder to play well with many internet technologies - web services use human-readable messaging 

Web Service Technologies  There are two types of web services: 1)SOAP Web Services <mark>1</mark> 2)REST Web Services 

- SOAP Web Services  SOAP stands for Simple Object Access Protocol  It is a messaging protocol for interchanging data in a decentralized and distributed environment 

- SOAP can work with any application layer protocol, such as HTTP, SMTP, TCP, or UDP 

- SOAP relies exclusively on the XML format to provide messaging services 

- <sup><mark>1</mark></sup> the protocol 

 Security, authorization, and error-handling are built into 

SOAP Web Services (2)  SOAP is more suitable for enterprise-level web services that require high security and transactions that are highly complex  SOAP is commonly used in financial services, payment gateways, telecommunication services, etc  One of the most well known SOAP APIs is PayPal’s public API that allows you to accept PayPal and credit <mark>1</mark> card payments 

# REST Web Services 

- REST stands for Representational State Transfer 

- REST is relatively new and has quickly become very popular 

- Many developers found SOAP cumbersome and hard to use 

- For example, working with SOAP in JavaScript means converting even the simplest of tasks into the required XML structure 

# REST Web Services (2) 

- REST on the other hand allows API providers to deliver data in multiple formats such as plain text, HTML, XML, YAML, and JSON 

- This is one of the most loved features of REST 

- Thanks to the increasing popularity of REST, the lightweight and human-readable JSON format has also quickly gained traction 

 In spite of its name, JSON is completely language-agnostic and can be used with any programming language - not just 

REST Web Services (3)  REST however, can only use the HTTP protocol for data transmission  REST also does not prescribe how to implement its principles at a lower level  Instead, it provides guidelines in the form of architectural principles or constraints but does not enforce them  Web services built following the REST architectural principles are called RESTful web services<sup><mark>1</mark></sup> principles: 

To create a REST API, you need to follow 5 architectural 

# REST Architectural Principles 

- 1) Uniform interface – Requests from different clients should look the same, that is, the same resource should not have more than one URI. 

- 2) Client-server separation – The client and the server should act independently. They should interact with each other only through requests and responses. 

- 3) Statelessness – There should not be any server-side sessions. Each request should contain all the information the server needs to know. 

- 4) Cacheable resources – Server responses should contain information about whether the data they send is cacheable or not. 

5) Layered system – There might be several layers of servers between the client and the server that returns the response. This should not affect 

SWE2040 Programming with Networks and Frameworks 

WEEK 11: Spring Boot & Web Services 

## Introduction 

 We are going to create a REST web service using Spring Boot  The web service will provide system details of the host server machine 

 The web service will be available at the following endpoint  <u>http://localhost:8080/api/computer</u> 

- We shall then consume this web service using a Java client 

## Introduction (2) 

 We shall therefore create two java applications, a server app and a client app 

- The server app shall be called **computer-service** 

- The client app shall be called **computer-client** 

- Follow the steps below to create the two apps 

## Server App Tutorial 

- 1) Navigate to https://start.spring.io to set up the app. 

- 2) Change the **Artifact** to **computer-service** which should also change the **Name** to the same. 

- 3) Change the **Package name** to **com.example.computerservice** 4) Click **Dependencies** and select **Spring Web** . 

- 5) Click **Generate** . 

- 6) Download the resulting ZIP file. 

- 7) Import this ZIP file from NetBeans. 

## Server App Tutorial (2) 

 Once your project has opened in Netbeans, add the following two Java classes to the project. 

 **Computer** and **ComputerController** 

- Add the following code shown in the next slides 

- Once you have typed the code shown for the Computer class, you should generate **getters** and **setters** for the Computer class 

Computer.java 

7 8 9 10 **1 1** 13 

public class Computer { private String os; private String osVersion; private String jdk; private int processors; 

## ComputerController.java 

1 package com.example.computerservice; 2 3 日import org.springframework.web.bind.annotation.GetMapping; 4 import org.springframework.web.bind.annotation.RequestMapping; 5 import org.springframework.web.bind.annotation.RestController; 6 @RestController @RequestMapping("/api") public class ComputerController { 10 11 @GetMapping("/computer") 12 日 public Computer getComputerDetails() { 13 Computer computer = new Computer(); 14 computer.set0s(System.getProperty("os.name")); 15 computer.set0sVersion(System.getProperty("os.version")); 16 computer.setJdk(System.getProperty("java.version")); 17 computer.setProcessors(Runtime.getRuntime().availableProcessors()); 18 19 return computer; 20 21 

## Server App Tutorial (3) 

 Build the application from Netbeans 

 Once it finishes building successfully, run the app from outside Netbeans using the terminal 

 You can test the service endpoint from a web browser just to make sure it’s up and running 

 If everything is okay, it’s now time to create the client app that will consume the web service 

## Client App Tutorial 

- 1) Navigate to https://start.spring.io to set up the app. 

- 2) Change the **Artifact** to **computer-client** which should also change the **Name** to the same. 

- 3) Change the **Package name** to **com.example.computerclient** 

- 4) Do not add any **Dependencies** . 

- 5) Click **Generate** . 

- 6) Download the resulting ZIP file. 

- 7) Import this ZIP file from NetBeans. 

## Hello World Tutorial (2) 

 Open the **build.gradle** file, and add the following dependencies 

13 14 repositories { 15 mavenCentral() 16 } 17 18 dependencies { 19 mp--:on, oer. implementation 'org.springframework:spring-web' implementation 'com.fasterxml.jackson.core:jackson-databind' 20 21 22 23 testImplementation 'org.springframework.boot:spring-boot-starter-test' 

## Client App Tutorial (2) 

 Add a **Computer** class to the project 

 This Computer class should be the same as the one you added in the computer-service app 

 Then, open the **ComputerClientApplication** class and add the following code 

## ComputerClientApplication.java 

9 @SpringBootApplication 10 public class ComputerClientApplication { 11 12 曰 public static void main(String[] args) { 13 SpringApplication.run(ComputerClientApplication.class, args); 14 15 Computer computer = getComputerDetails(); 16 System.out.println("Computer Details:"); 17 System.out.println("oS: " + computer.getOs()); 18 System.out.println("oS Version:" + computer.getOsVersion()); 19 System.out.println("JDK: " + computer.getJdk()); 20 System.out.println("Processors:" + computer.getProcessors()); 21 } 22 23 日 private static RestTemplate createRestTemplate() { 24 RestTemplate restTemplate = new RestTemplate(); 25 restTemplate.getMessageConverters().add(new MappingJackson2HttpMessageConverter()); 26 return restTemplate; 27 } 28 29 private static Computer getComputerDetails() { 30 RestTemplate restTemplate = createRestTemplate(); 31 String serviceURL = "http://localhost:8080/api/computer"; 32 Reet sr  esst s ε3 return response.getBody(); 34 } 35 } 

## Client App Tutorial (3) 

 Build the application from Netbeans 

 Once it finishes building successfully, run the app from outside Netbeans using another terminal 

 The client app should now be able to consume the service provided by the server app 

## Lab Exercise 1 

 

Edit your client app so that it can consume the same service from a different machine (your classmates machine). 

## Lab Exercise 2 

 

Create a GUI client using JavaFX, that can consume the web service. 

SWE2040 Programming with Networks and Frameworks 

WEEK 12: JPA and Spring Boot 

## Introduction 

 JPA stands for the Java Persistence API 

 JPA is a Java specification for accessing, persisting, and managing data between Java objects and a relational database 

 It provides a standard way to map Java objects to database tables and vice versa 

 It allows developers to work with database data using Java objects and reducing the need for boilerplate code 

## JPA Benefits 

- 1) Reduces boilerplate code by providing automatic mapping between Java objects and database tables 

- 2) Offers a standardized way of working with databases in Java applications, facilitating portability across different persistence providers 

- 3) Supports object-oriented programming principles, allowing developers to work with database data in a more intuitive way 

## Key JPA Concepts 

 **Entities** : Java classes representing objects that are stored in the database 

 Entities are annotated with @Entity and may have additional annotations to specify table mapping, relationships, etc.  **EntityManager** : Interface used to interact with the persistence context 

 It manages entity lifecycle, persistence, and querying operations 

## Key JPA Concepts (2) 

 **Persistence Context** : Represents a set of managed entity instances in which entity data is persisted and synchronized with the database 

- It acts as a cache of entity objects 

- **JPQL (Java Persistence Query Language)** : A query language similar to SQL but operates on entity objects rather than database tables 

 JPQL queries are executed against the database via the EntityManager 

## Key JPA Concepts (3) 

 **Relationships** : JPA supports various types of relationships between entities 

 These include One-to-One, One-to-Many, Many-to-One, and Many-to-Many, defined using annotations like @OneToOne, @OneToMany, etc. 

 **Primary Key Generation** : JPA provides strategies for generating primary key values, such as @GeneratedValue annotation for automatic generation 

## Key JPA Concepts (4) 

 **Transactions** : JPA operations are often performed within transactions to ensure data integrity and consistency  Transactions are managed using EntityManager or by using annotations like @Transactional 

## JPA Implementations 

 JPA is just a specification 

 Implementations of JPA are provided by various ORM (ObjectRelational Mapping) frameworks 

- These include Hibernate, EclipseLink, OpenJPA, etc. 

 Hibernate is one of the most widely used JPA implementations and offers additional features beyond the JPA specification 

## Java Persistence 



<!-- Start of picture text -->
Host ORM Layer<br>Application<br>Java<br>Persistence<br>ORM<br>Vendor<br>Java<br>PersistenceAPI Vendor JPAimplemen- Database<br>tation<br><!-- End of picture text -->

Spring Boot JPA Tutorial  JPA is widely used in Java EE and Spring applications for data persistence  Below is a JPA tutorial using Spring Boot <u><mark>7</mark></u>  <u>https://spring.io/guides/gs/accessing-data-jpa</u> 

## Lab Exercise 1 

 

Modify the tutorial done in the previous slide so that the saved data can be made available via a Web Service. 

## Lab Exercise 2 

 

Create a client app (either GUI or terminal-based) that can consume the Web Service created in the previous slide. 

