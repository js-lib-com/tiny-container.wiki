Schedule a timer for automatic creation with a timeout schedule based on a cron-like time expression.

## Configuration Exception
Tiny Container enforces Jakarta EE specification constrains for timer service and throws [ServiceConfigurationException](Service-Configuration-Exception) on container start if timeout callback method is static or final, does return a value or throws checked exception.

---

- [Annotations](Annotations)
