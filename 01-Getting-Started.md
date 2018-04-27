Now we want to get started with setting up a Cotton application.

**>>> Check out the code of this tutorial using [this](https://github.com/MantledIllusion/cotton-demo/tree/01_getting_started) branch.**

# Setting up the project

Create a new Java8 (or later) Maven project (our tutorial project will be named cotton-demo) and set up the POM.XML as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.mantledillusion.vaadin</groupId>
	<artifactId>cotton-demo</artifactId>
	<version>1.0.0</version>

	<name>cotton-demo</name>
	<description>Demo project for Cotton</description>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
	</properties>

	<dependencies>
		<dependency>
			<groupId>com.mantledillusion.vaadin</groupId>
			<artifactId>cotton</artifactId>
			<version>1.0.0.ALPHA10</version>
		</dependency>

		<dependency>
			<groupId>com.vaadin</groupId>
			<artifactId>vaadin-spring-boot-starter</artifactId>
			<version>3.0.0</version>
		</dependency>
	</dependencies>
</project>
```

As you can see, we used 2 dependencies:
* Cotton, for obvious reasons
* vaadin-spring-boot-starter to get Spring Boot for jump-starting our project

Now create a src/main/java folder structure in the usual pattern (the structure for this tutorial will be com.mantledillusion.vaadin.cotton.demo).

# Creating a simple View

We want to show something to the user, so we have to create a view - **_com.mantledillusion.vaadin.cotton.viewpresenter.View_**, to be specific. This abstract class is the basis for all views in Cotton. 

Extending it requires you to overwrite the _buildUI()_ method, which needs an instance of _com.vaadin.ui.Component_ to be returned. This component will be the one the view is displaying; for now, we will just return a Label with a caption we will recognize, nested in a layout that centralizes the label in the page.

Lastly, we will add the _@Addressed_ annotation to the View; your very first Cotton magic, that will map your view to the URL "**whateverYourDomainIs/CottonDemo/home**".

```java
@Addressed(value="CottonDemo/Home", redirects={@Redirect("")})
public class HomeView extends View {
	
	private static final long serialVersionUID = 1L;

	@Override
	protected Component buildUI(TemporalActiveComponentRegistry reg) throws Throwable {
		HorizontalLayout layout = new HorizontalLayout();
		layout.setSizeFull();
		
		Label label = new Label("Home View");
		layout.addComponent(label);
		layout.setComponentAlignment(label, Alignment.MIDDLE_CENTER);
		
		return layout;
	}
}
```

Note the created _@Redirect_ in for the empty path "" in the _@Addressed_ annotation; it will cause all requests to the tomcat's root to be redirected to our view.

# Setting up the Servlet

In native Vaadin, the root of your application's representation is Vaadin's UI class. Cotton overrides this class to do its magic, so you do not have to override it yourself. Instead, you override the **_CottonServlet_**, which gives you the exact same options as the UI would have, with the opposite that your configuration done in the servlet only has to be executed once on server startup instead of every time a UI instance is created for a new session.

First extend the abstract **_CottonServlet_** class, which will require you to implement the _configure()_ method. It will have to return an instance of **_UrlResourceRegistry_**. This registry contains all of the URL->View mappings your application might have. These mapping are static, so we will set up the registry as a static field and return it in the method:

```java
@WebServlet("/*")
public class CottonDemoServlet extends CottonServlet {

	private static final long serialVersionUID = 1L;

	@Override
	protected UrlResourceRegistry configure(TemporalCottonServletConfiguration config) {
		UrlResourceRegistry resourceRegistry = new UrlResourceRegistry();
		resourceRegistry.registerViewResource(HomeView.class);
		return resourceRegistry;
	}
}
```

Note how we used _registerViewResource()_ to register the _**HomeView**_ class we created in the first chapter. The registry will take the URL to map the view to from the _@Addressed_ annotation.

Also have a look at the ```@WebServlet("/*")``` annotation on your **CottonDemoServlet** class; it will be used by Spring Boot to map the servlet on the root of the URL path. Note that Cotton manages the URLs of views by itself, so the **_CottonServlet_** implementation should always be registered at a variable (hence the "/*") base path.

# The Server

As we are using Spring Boot, we will need an application starter that triggers Spring Boot to initialize:

```java
@SpringBootApplication
@ServletComponentScan
public class CottonDemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(CottonDemoApplication.class, args);
	}
}
```

Now you can start everything up using the **_CottonDemoApplication_**_.main()_ method (For example in a run configuration of your IDE).

Spring Boot will start up an embedded Tomcat that runs your Spring Boot application, which will do a Spring servlet component scan for possible components, finding our ```@WebServlet``` annotated servlet and mapping it to the root URL.

Your frist CottonUI can now be accessed using http://localhost:8080/ in your browser. When visiting it, you will be redirected to the **_HomeView_**'s URL immediately.

Congratulations, everything is set up!