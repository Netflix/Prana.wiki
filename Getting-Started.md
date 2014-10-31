# Download
You could download a standalone jar of current release from [here](https://bintray.com/)

# Installation
Prana is a standalone JVM application which is configured to listen on port 8078, but could be changed by passing the port number via a command line argument.
Prana supports the following command line arguments -

```
-a (--app-name) VAL    : Parent host application name
-p (--http-port-api) N : Http Port of Prana Serve
```

Users could choose to use upstart, systemd or any other appropriate process supervision mechanism to run Prana.
