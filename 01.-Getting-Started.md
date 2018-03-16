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
			<version>1.0.0.ALPHA4</version>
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

# Setting up the UI

Just as in native Vaadin, the UI is your root component - you just don't use **_com.vaadin.ui.UI_**, but **_com.mantledillusion.vaadin.cotton.CottonUI_**.

First extend the abstract **_CottonUI_** class, which will require you to implement the _configure()_ method. It will have to return an instance of **_UrlResourceRegistry_**. This registry contains all of the URL->View mappings your application might have. These mapping are static, so we will set up the registry as a static field and return it in the method:

```java
@SpringUI(path="*")
public class CottonDemoUI extends CottonUI {

	private static final long serialVersionUID = 1L;
	
	private static final UrlResourceRegistry URL_REGISTRY = new UrlResourceRegistry();
	
	static {
		URL_REGISTRY.registerViewResource(HomeView.class);
	}

	@Override
	protected UrlResourceRegistry configure(TemporalUIConfiguration configuration) {
		return URL_REGISTRY;
	}
}
```

Note how we used _registerViewResource()_ to register the _**HomeView**_ class we created in the first chapter. The registry will take the URL to map the view to from the _@Addressed_ annotation.

Also note the ```@SpringUI("*")``` annotation on your **CottonDemoUI** class; it will be used by Spring Boot to map the UI on the root of the URL path.

# The Server

As we are using Spring Boot, we will need an application starter that triggers Spring Boot to initialize:

```java
@SpringBootApplication
public class CottonDemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(CottonDemoApplication.class, args);
	}
}
```

Now you can start everything up using the **_CottonDemoApplication_**_.main()_ method (For example in a run configuration of your IDE).

Spring Boot will start up an embedded Tomcat that runs your Spring Boot application, which will do a Spring component scan for possible components, finding our ```@SpringUI``` annotated UI and mapping it to the root URL.

Your frist CottonUI can now be accessed using http://localhost:8080/ in your browser.

Congratulations, everything is set up!

# Advanced URL pathing (or: also deploying something else along with Cotton)

In the tutorial above, Cotton is the only thing running on our embedded Tomcat, so it can be mapped to the root URL path without any problem.

But if you want something to run along with Cotton on the same server, you will have to deploy Cotton on a sub path.

If you just want an application that does not use pathing between its different views at all, its fine to use ```@SpringUI("CottonDemo")``` on your UI. If your views should be reachable on different sub paths of your UI's path, it won't. 

**IMPORTANT:** Cotton operates by managing the requests on different URLs itself, which means the CottonUI always has to be deployed as the root of all its views, so it will be requested for all sub paths of the UI's own path.

As a consequence, the intuitive solution would be using ```@SpringUI("CottonDemo/*")``` on your UI - that would be a sub path and requests to further sub paths of this would also hit the UI , right? Well, Gotcha! I have used several tutorials and documentations, used ** instead of a single *, debugged some hours into this... but somewhere in the vaadin-spring configuration this fails; your UI will become unreachable. It will be reachable using ```@SpringUI("CottonDemo")```, but then all sub paths will not be mapped to the CottonUI, so it will not be able to handle them. **I had this problem in vaadin-spring-boot-starter 3.0.0**, maybe later versions will fix this.

**The clean solution**: Writing a tiny servlet that does the URL path delegation to your UI.

Write a small servlet like this:

```java
@WebServlet(value = "/CottonDemo/*", asyncSupported = true)
public class CottonDemoServlet extends SpringVaadinServlet {

	private static final long serialVersionUID = 1L;

	@Override
	protected VaadinServletService createServletService(DeploymentConfiguration deploymentConfiguration)
			throws ServiceException {
		VaadinServletService serv = super.createServletService(deploymentConfiguration);
		serv.addSessionInitListener(new CottonSessionInitInterceptor(CottonDemoUI.class));
		return serv;
	}
}
```

The used **CottonSessionInitInterceptor** will cause an immediate delegation to your UI.

Remove the ```@SpringUI``` annotation from your UI, change the redirect on your view to ```@Redirect("CottonDemo")``` and add the annotation ```@ServletComponentScan``` to your Spring Boot application starter; you are done.