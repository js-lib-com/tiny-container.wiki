Container injector uses `jakarta.inject.Provider` to create instances. There are two kind of providers:
- provisioning provider that create a new instance every time is invoked,
- scoped provider that has a cache associated with a context and create only one instance per context.

In order for a managed class to be handled by a scoped provider it should be annotated with a scoped annotation. Current container implementation uses next scopes:
1. [@ApplicationScoped](Application-Scoped-Annotation),
2. [@Singleton](Singleton-Annotation)
3. [@SessionScoped](Session-Scoped-Annotation),
4. [@RequestScoped](Request-Scoped-Annotation).

A scoped provider creates a new instance on the fly - delegating the provisioning provider, caches and reuses the instance while associated context is active and removes it from cache when context is terminated. Once instance removed from cache is candidate for garbage collector.

Is obvious that a scoped instance has a life span, lasting from its creation till associated context end. There are two callbacks a scoped class can register using annotations:
- [@PostContruct](PostConstruct-Annotation) - invoked when scoped instance is newly created, but not when reused from cache,
- [@PreDestroy](PreDestroy-Annotation) - invoked just after instance removed from provider cache, becoming candidate for garbage collector.

