## Application Boostrap
Here are overall steps performed by bootstrap logic. It is executed for every application deployed on web server.
  
- initialize server if not already initialized, see {@link Server#init(ServletContext)},
- create {@link AppConfigBuilder} and parse application configuration object,
- create web container and load it from created configuration object, see {@link ContainerSPI#load(Config)},
- create {@link App} instance and save it to servlet context attribute,
- finalize web container creation by calling {@link ContainerSPI#start()}.
  
For completeness here are application deployment steps, excerpt from spec:

- Instantiate an instance of each event listener identified by a <code>listener</code> element in the deployment descriptor.
- For instantiated listener instances that implement ServletContextListener, call the contextInitialized() method.
- Instantiate an instance of each filter identified by a <code>filter</code> element in the deployment descriptor and call each filter instance’s init() method.
- Instantiate an instance of each servlet identified by a `servlet` element that includes a `load-on-startup` element in the order defined by the load-onstartup element values, and call each servlet instance’s init() method.


