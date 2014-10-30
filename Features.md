[Overview of key features]
###Discovery Registration
Prana registers the parent application with [Eureka](https://github.com/Netflix/eureka) and hence makes the parent application “discoverable” inside the services infrastructure.

<!--- ###Atlas integration
Prana provides an HTTP endpoint using which the parent application can publish metrics to Atlas. -->

###Proxy
Prana proxies requests to other micro-services using [Hystrix](https://github.com/Netflix/Hystrix) and [Ribbon](https://github.com/Netflix/ribbon) hence enabling the parent application to invoke other micro-services using the same resilient stack as used by other JVM based applications.

###Healthcheck
Advertises the healthcheck endpoint to Eureka and provides an extensible healthcheck implementation, which involves checking the health of the parent application.

###Admin UI
Because Prana is a [Karyon](https://github.com/Netflix/karyon) application, it comes with an administration UI (:8077)

###Hermes Asset Download
Prana can use Hermes to download assets on the local filesystem, which can be used by the parent application by convention.
