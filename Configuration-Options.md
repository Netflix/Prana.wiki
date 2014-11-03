## Client library configuration
NetflixOSS java libraries allows extensive configuration using property files. Prana allows users to configure the libraries which are bundled by dropping appropriate configuration files.

Please consult the documentation of [Eureka](https://github.com/Netflix/eureka), [Ribbon](https://github.com/Netflix/ribbon), [Hystrix](https://github.com/Netflix/hystrix) and [Archaius](https://github.com/Netflix/archaius) to configure each of them. 

## Prana Configuration
In addition to the command line configuration that Prana supports which was covered in the [[Getting Started]] section, additional JVM arguments could be passed via PRANA_OPTS in your environment.

For example the external health check URL could be setup using PRANA_OPTS. The following example shows how Prana could be used to check do health checks for Mesos Master if it runs on the default 5050 port.
```
PRANA_OPTS="-Dprana.host.healthcheck.url=http://localhost:5050/status"
```