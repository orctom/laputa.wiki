### Why Bothering With a Servlet Container?

I just need a service, producing data in JSON or XML, or some binary format, why I have to bother with a servlet container?

While developing the service, I have to:
* make it a web project
* have it deployed to a servlet container 

Web project requires a web.xml, can be optional now, but I'll still have to declare that in pom/gradle...

For embedded servlet container such as Jetty, Jetty plugin works nice, but when I need to add breakpoints and debug my code, I have to do some extra jobs. 

For standalone servlet containers such as Tomcat, I have to delete all other applications from it, otherwise it starts up with a bunch of unrelated applications, take longer time to (re)start and is also a wasting of resource. 

_Can't I just create a simple Java project and use a main method to start my service? Which is also container (such as Docker) friended._ 

### The Service Doesn't Look Like a _service_

When I'm writing a service, the service class doesn't look like a _service_, the return type could be bound to some framework specific model.

_Can't my service classes be just POJOs? So that I could choose whatever types as the parameters and return types of the methods, and easier to write test cases_

***

**All these are distracting me from focus on implementing the business logic in my service.**
`Laputa` is here saving me from those trivial things. 

***

### What If I Need To Serve a Few Web Pages
Due to the simplicity with `Laputa`, I prefer not to go back to a servlet container.

So Laputa employs a template engine, grasp the data object returned from the service method, and put it into a HTML template, that's a web!