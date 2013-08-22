The Engine is a Java implementation of a RESTful HTTP server representing the SicsthSense cloud presence.

It uses [DropWizard](http://dropwizard.codahale.com/), which is a distribution of popular Java frameworks ([Jetty](http://www.eclipse.org/jetty/),[Jersey](http://jersey.java.net), [Jackson](http://jackson.codehaus.org/), slf4j, etc.). Other external libraries used include:[Atmosphere](http://async-io.org/) (for websockets). A [MySQL](http://www.mysql.com/) server is required for the data storage.

The build system is maven, allowing automatic dependency management for all of the included 3rd party libraries.

To build the engine simply:

`$ mvn package`

This will create the server in a self-contained .jar file _sicsthsense/engine/target/engine-1.0-SNAPSHOT-shaded.jar_

To run this server:

`$ ./runJar.sh`

There is also a breakdown of the [[codebase]]