Apache Tomcat integration...

Tomcat start up process:
- Instantiate an instance of each event listener identified by a `listener` element in the deployment descriptor.
- For instantiated listener instances that implement ServletContextListener, call the contextInitialized() method.
- Instantiate an instance of each filter identified by a <code>filter</code> element in the deployment descriptor and call each filter instance’s init() method.
- Instantiate an instance of each servlet identified by a `servlet` element that includes a `load-on-startup` element in the order defined by the load-onstartup element values, and call each servlet instance’s init() method.
