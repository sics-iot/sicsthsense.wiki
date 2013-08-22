The Engine is a Java implementation of a RESTful HTTP server representing the SicsthSense cloud presence.

It uses [DropWizard](http://dropwizard.codahale.com/), which is a distribution of popular Java frameworks ([Jetty](http://www.eclipse.org/jetty/), Jackson, Atmosphere, etc.).

The build system is maven, allowing automatic dependency management for all of the included 3rd party libraries.

To build the engine simply:
`$ mvn package`

This will create the server in a self-contained .jar file sicsthsense/engine/target/engine-1.0-SNAPSHOT-shaded.jar

To run this server:
`$ ./runJar.sh`