Prana is a [Karyon](https://github.com/Netflix/karyon) & [RxNetty](https://github.com/ReactiveX/RxNetty) based standalone Java server application that exposes java based client libraries of various NetflixOSS services over an HTTP API.

As a sidecar application, Prana is conceptually “attached” to the main application and complements it by providing features that are otherwise available as libraries within a JVM-based application.

We use Prana extensively within Netflix alongside application built in non-jvm programming language like Python and NodeJS or services like Memcached, Spark and Hadoop.

