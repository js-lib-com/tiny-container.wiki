Business code reuse is promoted by reducing business services dependencies; in fact one can create a backend using only Java SE and Jakarta EE annotations. This way business logic can be executed in any application server or compatible runtime. 

For execution context lacking Jakarta EE implementation we can wrap business logic into Tiny Container and deploy resulting bundle; for non trivial applications Tiny Container overhead is absolutely acceptable.

## Applications Server
![](images/business-code-portability-app-server.svg)

## Micro-Services
![](images/business-code-portability-micro-services.svg)

## Mobile Applications
![](images/business-code-portability-android.svg)

## Web Applications
![](images/business-code-portability-web-app.svg)

## Standalone Applications
![](images/business-code-portability-standalone-app.svg)
