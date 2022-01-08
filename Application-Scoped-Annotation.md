`jakarta.enterprise.context.ApplicationScoped` is a scope annotation used to mark managed classes. Application instances marked with `@ApplicationScoped` annotation are bound to application life cycle; they are created on the fly then cached and reused as long application is active.

Deprecated Javax annotation `javax.enterprise.context.ApplicationScoped` is also supported.

This annotation is a JEE compliant alternative for [injector singleton](Singleton-Annotation), useable on web application context. All described on [@Singleton](Singleton-Annotation), including life span and life cycle management, applies also to `@ApplicationScoped` annotation.