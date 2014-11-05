# Introduction
Prana is a [Karyon](https://github.com/Netflix/karyon) & [RxNetty](https://github.com/ReactiveX/RxNetty) based application that exposes features of java based client libraries of various NetflixOSS services over an HTTP API.

As a sidecar application, Prana is conceptually “attached” to the main application and complements it by providing features that are otherwise available as libraries within a JVM-based application.

We use Prana extensively within Netflix alongside applications built in non-jvm programming language like Python and NodeJS or services like Memcached, Spark, and Hadoop.

# Features
* Advertising applications via the [Eureka](https://github.com/Netflix/eureka) Service Discovery Service
* Discovery of hosts of an application via [Eureka](https://github.com/Netflix/eureka)
* Health Check of services
* Load Balancing http requests via [Ribbon](https://github.com/Netflix/ribbon)
* Fetching Dynamic Properties via [Archaius](https://github.com/Netflix/archaius)

# Road Map
* Ability to extend the http api by adding custom RxNetty request handler via Groovy scripts. [More Details](https://github.com/netflix/Prana/issues/4)
* Add support for command based Health Check handlers
* Consideration of moving external configuration support from Prana down into Karyon 2.0 base.