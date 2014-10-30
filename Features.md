[Overview of key features]
###Discovery Registration
Prana registers the parent application with discovery and hence makes the parent application “discoverable” inside Netflix infrastructure.

<!--- ###Atlas integration
Prana provides an HTTP endpoint using which the parent application can publish metrics to Atlas. -->

###Proxy
Prana proxies requests to other micro-services using Hystrix and NIWS hence enabling the parent application to invoke other micro-services inside Netflix using the same resilient stack as used by other JVM based applications.

###Healthcheck
Advertises the healthcheck endpoint to discovery and provides extensible healthcheck implementation, which involves checking the health of the parent application.

###Admin UI
Because Prana is a base-server application, it comes with an administration UI (:8077)

###Hermes Asset Download
Prana can use Hermes to download assets on the local filesystem, which can be used by the parent application by convention.
