### Application Descriptor
File `WEB-INF/app.xml` that define injector bindings. This file uses a domain specific language- see [Injector Bindings DSL](Injector-Bindings-DSL).

### Binding
An injector binding is a relation between an [interface class](#Interface-Class) and an [implementation class](#Implementation-Class).

### Business Code
Application code that deals with business services. It is named `business code` to emphasize that application should focus only on concrete business, but not on support logic, which should be provided by containers.

### Cat Principle
Given a certain job provides a single, obvious way to accomplish it. The name is inspired Aesop fable [The Cat and the Fox](http://fables.kids-cademy.com/play.htm?fable=the-cat-and-the-fox). It can be also found on [The Zen of Python](https://www.python.org/dev/peps/pep-0020/) phrased as: `There should be one-- and preferably only one --obvious way to do it`.

### Container
A package supplying services for managed classes.

### Implementation Class
A concrete class that can be instantiated. On [injector](#Injector), implementation class is used by provisioning provider

### Injector

### Interface Class
Interface class is a class used to identify both [managed classes](#Managed-Class) and [injector bindings](#Binding). It usually is indeed Java interface. Anyway, it can be as well an abstract or even a concrete base class; the point is, interface class ... [implementation class](#Implementation-Class) must be assignable to its interface class.

### JPA
Jakarta Persistence API is the normative specification for persistence services into both standard and enterprise editions.

### Managed Class
Class managed by container.

### Managed Method
Method belonging to a managed class.

### Net Method
Managed method annotated as @Remote or belonging to a net class.

### Managed Instance
Instance of a managed class, created by container as opposite by new operator.

### Provider

### Provisioning Provider
A [provider](#Provider) without [scope](#Scope). Provisioning provider always create new instances.

### Scope
Into [injector](#Injector) context a scope is an instance life span. A scoped instance is created once and reused, provided the instance is retrieved while program flow is in defined scope.

### Scoped Provider
A [provider](#Provider) with [scope](#Scope). Instances created by scoped providers have life cycle and both [@PostConstruct](PostConstruct-Annotation) and [@PreDestroy](PreDestroy-Annotation) handlers are executed.

### Smart Clients
Devices used to run the client part from client-server architecture. Client devices are not dumb anymore, for a decade or more now. There is no need to load presentation from server; load content and create presentation customized for device, on client.

---
Last updated 1/12/2022.
