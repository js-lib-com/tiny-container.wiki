Annotation `jakarta.ejb.Remote` is used by [Web Services](Web-Services) to declare a managed class remotely accessible via a remote access protocol. Tiny Container uses `@Remote` as a mark annotation and its value is ignored. 

`@Remote` annotation may be accompanied by security related annotations: [@DenyAll](DenyAll-Annotation), [@PermitAll](PermitAll-Annotation) and [@RolesAllowed](RolesAllowed-Annotation). By default, if there is no security annotation declared, all methods are remotely accessible.

Usually `@Remote` annotation is used on managed class interface but is legal to declare it on implementation too.

```java
@Remote
public class IServiceRemote {
}
```

## Warning
If no security annotations are used, security service is not enabled and all methods of the remote managed class are remotely accessible.

## References
- [Web Services](Web-Services)
- [HTTP-RMI Service](HTTP-RMI-Service)
- [REST Service](REST-Service)
- [DenyAll Annotation](DenyAll-Annotation)
- [PermitAll Annotation](PermitAll-Annotation)
- [RolesAllowed Annotation](RolesAllowed-Annotation)
- [Annotations](Annotations)

---
Last updated 1/9/2022.
