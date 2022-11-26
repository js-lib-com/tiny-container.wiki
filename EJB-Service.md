Invoke a remote managed instance via [HTTP-RMI](HTTP-RMI-Service) protocol. Remote managed class should be declared as [@Remote](Remote-Annotation).

## Server Application
On remote application implement a service with an interface declared as remote.

```java
@Remote
@PermitAll
public interface IHumanResourcesRemote {
	Employee getEmployee(int employeeID);
}
```

Implementation is private to server application and exposes remotely only services declared by remote interface.

```java
@Stateless
public class HumanResources implements IHumanResourcesRemote {
	public Employee getEmployee(int employeeID) {
		...
		return employee;
	}
}
```

## Project Integration
Server application has a compile time dependency on [@Remote](Remote-Annotation) annotation that is provided by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API), included in every Tiny Container application.

On runtime depends on `http-rmi` module that should be included.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-http-rmi</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## Client Application
On local application - acting as a client for remote application, inject remote interface.

```java
public class CustomerService {
	@EJB
	private IHumanResourcesRemote humanResources;

	public void getContract(int employeeID) {
		Employee employee = humanResources.getEmployee(empoyeeID);
	}
}
```

## Project Integration
Client application has a compile time dependency on [@EJB](EJB-Annotation) annotation that is provided by [j(s) EE API](https://github.com/js-lib-com/api/wiki/EE-API), included in every Tiny Container application.

On runtime depends on `ejb` module that should be included.

```xml
<dependency>
	<groupId>com.js-lib</groupId>
	<artifactId>tiny-ejb</artifactId>
	<version>1.3.3</version>
	<scope>provided</scope>
</dependency>
```

## Deployment
On runtime were client application is deployed, `@EJB` annotation required an environment variable that declares remote service implementation URL. This environment variable is similar to a [JNDI simple environment entry](Resource-Injection-Service#simple-environment-entry) and has the name `${interface-qualified-name}.url`, for example `com.server.IHumanResources.url`. 

`@EJB` environment value should be the URL of the server application where remote service implementation is running. If remote application is not on server root, its context should be included. Here is an example from Tomcat context descriptor.

```xml
<Context>
	<Environment name="com.server.IHumanResources.url" type="java.lang.String" value="https://com.server/" />
</Context>
```

The same configuration using `ejb.properties` file.

- ejb.properties
```properties
com.server.IHumanResources=1
ejb.1.nodes=a
ejb.1.node.a.url=https://10.138.44.31:2345/api/
```

An EJB service with load balancer.

- ejb.properties
```properties
com.server.IHumanResources=1

ejb.1.selector=com.jslib.container.loadbalancer.RoundRobinSelector
ejb.1.timeout.connection=4000
ejb.1.timeout.response=10000

ejb.1.nodes=a,b,c

ejb.1.node.a.url=https://10.138.44.31:2345/api/
ejb.1.node.a.ssl.fail=ignore
ejb.1.node.a.username=
ejb.1.node.a.password=
ejb.1.node.a.priority=0
ejb.1.node.a.maxload=0.1

ejb.1.node.b.url=http://10.138.44.32/
ejb.1.node.c.url=http://10.138.44.33/
```

