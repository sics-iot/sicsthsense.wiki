The Engine is a Java implementation of a RESTful HTTP server representing the SicsthSense cloud presence.

It uses [DropWizard](http://dropwizard.codahale.com/), which is a distribution of popular Java frameworks ([Jetty](http://www.eclipse.org/jetty/),[Jersey](http://jersey.java.net), [Jackson](http://jackson.codehaus.org/), [JDBI](http://www.jdbi.org/), [slf4j](http://www.slf4j.org/), etc.). Other external libraries used include: [Atmosphere](http://async-io.org/) (for websockets). A [MySQL](http://www.mysql.com/) server is required for the data storage.

The build system is [Maven](http://maven.apache.org/), allowing automatic dependency management for all of the included 3rd party libraries.

To build the engine from the _/engine_ directory simply:

`$ mvn package`

This will create the server in a self-contained .jar file _/engine/target/engine-1.0-SNAPSHOT-shaded.jar_

To run this server:

`$ ./runJar.sh`

This Wiki also contains a breakdown of the [[codebase]]