This article is a guideline for writing custom container services.

On business logic, container [services](Container-Services) are declared using standard JEE [annotations](Annotations) and these services are demned to be standard. This is because business logic depending only on [j(s) JEE API](https://github.com/js-lib-com/api/tree/master/jee-api) are portable on any JEE container. 

Anyway, there are couple optional services provided by Tiny Container and custom services are supported. In fact is a good practice to add a custom container service when there is functionality common to multiple business modules.

## Service Annotation
First step in creating a container service is to decide annotations that should be used by business logic in order to actually use that container service. Ideally should use JEE annotations in which case custom container service should observe annotation specific behavior, as implemented by standard containers.

Anyway, custom annotations are acceptable.
