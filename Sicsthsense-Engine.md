The Engine is a Java implementation of a RESTful HTTP server representing the SicsthSense cloud presence.

It uses DropWizard, which is a distribution of popular Java frameworks (Jetty, Jackson, Atmosphere, etc.).

The build system is maven, allowing automatic dependency management for all of the included 3rd party libraries.

To build the engine simply:
$ mvn package

To run this server:
$ ./runJar.sh