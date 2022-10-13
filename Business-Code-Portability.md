Business code should focus on concrete business logic and it should be independent on specific runtime. Ideally it should depend only on other business services but not on specific infrastructure implementation.

Using Tiny Container business code reuse is promoted by reducing business services dependencies; in fact one can create a backend using only Java SE and Jakarta EE annotations. This way business logic can be executed in any Jakarta EE application server or compatible runtime. 

For execution context lacking Jakarta EE implementation we can wrap business logic into Tiny Container and deploy resulting bundle; for non trivial applications Tiny Container overhead is absolutely acceptable.

In our case study we have some business logic noted BLi and container services CSi provided by a Jakarta EE implementation. It is not required to have a full Jakarta EE implementation but only for services actually needed by business logic.

Note that in all deployment scenarios business logic is exactly the same. No change on code base but only different build tools.

## Web Applications
Web applications use a browser to run user interface and access backend services using HTTP and JSON. Both [HTTP-RMI](HTTP-RMI-Service) and [REST](REST-Service) protocols are supported.

Backend logic is deployed on Java web servers like Tomcat or Jetty with Tiny Container libraries included. User interface is loaded by browser from a HTTP server like Apache or NGINX that acts also as an API gateway, proxying user interface requests to web servers.

![](images/business-code-portability-web-app.svg)

Business logic uses Tiny Container services via Jakarta EE annotations and is not aware it is running on a web server. Tiny Container life cycle is controlled by the web server by means of standard servlet context listener interface. For that every web application should declare the listener on web descriptor file.

```xml
<web-app>
	<listener>
		<listener-class>js.tiny.container.servlet.TinyContainer</listener-class>
	</listener>
</web-app>
```

## Android Applications
The same business logic - with unchanged code base, can be executed on Android devices using Tiny Container in embedded mode, see [Embedded Container](Embedded-Container). On Android project only need to add business logic .jar on module dependencies and Gradle will take care to include Tiny Container services on which business logic depends.

![](images/business-code-portability-android.svg)

In this case user interface is also Java bytecode and can invoke business logic interfaces via member access (dot) operator. Since Tiny Container is running in embedded mode business logic is wrapped in Java dynamic proxy that takes care to enact container services.

Tiny Container being so small and modular its overhead is acceptable event for an Android application.

## Micro-Services
When running as micro-services business logic can be split across multiple Docker containers, every container with its own Tiny Container instance and container service modules.

Tiny Container is running in web server mode and needs a servlet container - in this case Tiny Server, a minimal servlet server implementation optimized for limited resources consumption.

![](images/business-code-portability-micro-services.svg)

User interface is running in its own Docker container and can use any technology. Also note that every business container loads only container services actually used by its business logic.

## Applications Server
To deploy business logic on an application server need to create an application archive .ear file that contains business logic .jar file and user interface servlets plus application descriptor - application.xml.

Note that business logic .jar file is the same used in the other use cases.

![](images/business-code-portability-app-server.svg)

In this case container services are provided by application service implementation and Tiny Container is not used at all.

## Standalone Applications
Business logic .jar file with Tiny Container running in embedded mode can be also deployed in an Eclipse Rich Client Platform application.

![](images/business-code-portability-standalone-app.svg)

In this case business code is invoked using Java member access operator.

---
Last updated 4/12/2022
