# Welcome to Dropwizard

*Dropwizard is a sneaky way of making fast Scala web services.*

It's a little bit of opinionated glue code which bangs together a set of libraries which have historically not sucked:

- [Jetty](http://www.eclipse.org/jetty/) for HTTP servin'.
- [Jersey](http://jersey.java.net/) for REST modelin'.
- [Guice](http://code.google.com/p/google-guice/) for dependency injectin'.
- [Fig](https://github.com/codahale/fig) for JSON configurin'.
- [Jerkson](https://github.com/codahale/jerkson)/[Jackson](http://jackson.codehaus.org) for JSON parsin' and generatin'.
- [Logula](https://github.com/codahale/logula)/[Log4j](http://logging.apache.org/log4j/1.2/) for loggin'.
- [Metrics](https://github.com/codahale/metrics) for figurin' out what your service is doing in production.

[Yammer](https://www.yammer.com)'s high-performance, low-latency, Scala services all use Dropwizard. In fact, Dropwizard
is really just a simple extraction of [Yammer](https://www.yammer.com)'s glue code.

We don't have nearly enough [[documentation]] right now.

# [[Tutorials]]
The quickest way to go from zero to hero using Dropwizard.

* **[[How to build a super-scalable enterprise Hello World service|Tutorials-HelloWorld]]**: Start here to begin kicking ass and taking names using Dropwizard in the time it takes you to download a bunch of JARs.
* **[[How to deploy a Dropwizard service|Tutorials-Deploying]]**: Start here for a straight-forward example of taking a Dropwizard service out into the real world.

Now start kicking some ass.

# [[Topic Guides]]
How to do various Dropwizardy things.

* [[Adding A Health Check|Topics-HealthChecks]]
* [[Adding A Resource|Topics-Resources]]
* [[Adding A Module|Topics-Modules]]
* [[Adding A Command|Topics-Commands]]
* [[Adding A Managed Class|Topics-LifecycleManagement]]

# [[Troubleshooting]]
What to do when you encounter a sadness.

* [[Problems with Guice?|Troubleshooting-Guice]]
* [[Problems with Jersey?|Troubleshooting-Jersey]]
