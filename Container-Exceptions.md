Exceptions thrown by Tiny Container, core or service modules.

- [Authorization Exception](#Authorization-Exception)
- [Illegal Argument Exception](#Illegal-Argument-Exception)
- [Illegal State Exception](#Illegal-State-Exception)
- [No Context Param Exception](#NoContextParamException)
- [Service Configuration Exception](#Service-Configuration-Exception)

## Authorization Exception
Attempt to access private resource without proper authorization. 

Checked exception `js.tiny.container.spi.AuthorizationException` is thrown by [security service](Security-Service) when there is an attempt to access a private resource but requester is not authenticated or does not have authorization for that particular resource.

In the most generic use case one can access private resources only after authentication. It is reasonable to consider normal flow when access private resources after authentication and breaking this normal flow as exception.

## Illegal Argument Exception
An argument has a not expected value. For example invalid syntax for a timer schedule expression.

## Illegal State Exception
An object is not in the right state, e.g. managed class with multiple post-construct methods or with overloaded methods.

## No Context Param Exception
Missing mandatory context parameter.

Runtime exception `js.tiny.container.contextparam.NoContextParamException` is thrown by [context parameter service](Context-Parameter-Service) if a mandatory parameter is not defined on runtime context.

This exception is critical and prevent container from starting but there is stack trace dump on logger.

## Service Configuration Exception
Container service invalid configuration.

Runtime exception `js.tiny.container.spi.ServiceConfigurationException` is thrown on container service configuration fail, usually because of service specifications constrains not respected by business logic.

This exception is critical and prevent container from starting but there is stack trace dump on logger.

---
Last updated 1/18/2022.
