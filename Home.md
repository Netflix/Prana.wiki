Prana is a [Karyon](https://github.com/Netflix/karyon) & [Zuul](https://github.com/Netflix/zuul) based standalone Java server application that provides [Eureka](https://github.com/Netflix/eureka) and proxy services when bundled into an AMI.

As a sidecar application, Prana is conceptually “attached” to the main application and complements it by providing features that are otherwise available as libraries within a JVM-based application.

Prana registers the parent application with Eureka and provides healthcheck/discovery status update functionality. Prana is registered as a Linux service and accepts HTTP requests for various platform related CRUD operations. Prana can also proxy requests to any other web service that is registered with Eureka.
