# Download
You can download a distribution of current release from [here](http://dl.bintray.com/netflixoss/Prana/Prana-0.0.1.zip)

The Prana distribution is shipped as a zip file which contains the scripts and all the jars which it depends on. Prana is built with JDK 7, so systems with JRE 7 or above should be able to run Prana.

# Installation
Prana is a standalone JVM application which by default is configured to listen on port 8078, but could be changed by passing the port number via a command line argument.
Prana supports the following command line arguments -

```
-a (--app-name) VAL    : Parent application name
-p (--http-port-api) N : Http Port of Prana Server
-c (--config) VAL      : Prana configuration file
```

Users could choose to use upstart, systemd or any other appropriate process supervision mechanism to run Prana.

Prana doesn't daemonize itself so user's process supervision system can take full control around how to daemonize it. By default Prana logs into STDOUT, but this could be changed by overriding log4j properties in the user defined configuration file.