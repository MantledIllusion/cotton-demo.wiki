This Wiki will show you some in-depth examples on how to utilize Cotton. **It is currently based on Cotton version 1.0.0**.

The master of the **cotton-demo** repository is the basis all of the tutorials work with. It is based on a [Spring Initializr](https://start.spring.io/) with a Vaadin dependency; then Vaadin was exchanged with Cotton.

The repositories' branches are related to the tutorials you will find in this wiki. The wiki always starts with the master as a basis; at the end of each tutorial, the code of the respective branch will be reached.

The master and all of the branches can be started directly from your IDE by running the **CottonDemoApplication**'s _main()_ method; Spring Boot will start up an embedded local Tomcat that runs your Cotton application. 

The application's views can be viewed by opening your browser with an URL depending on the URL you used on the views. All of the tutorials have a **HomeView** class that is redirected to from the root-URL of the embedded Tomcat, so navigating to http://localhost:8080/ will redirect you to that view.

Spring Boot is used here, because it enables you to actually see what you are doing in 2 minutes flat after starting to play around. If you want to use the master as a starting point for a serious project, have a look at [this](https://docs.spring.io/spring-boot/docs/current/reference/html/build-tool-plugins-maven-plugin.html) article on how to get a deployable, Maven build .jar/.war for your application server.