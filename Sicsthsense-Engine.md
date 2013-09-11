The Engine is a Java implementation of a [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer) [HTTP](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) server representing the SicsthSense cloud presence.

It uses [DropWizard](http://dropwizard.codahale.com/), which is a distribution of popular Java frameworks ([Jetty](http://www.eclipse.org/jetty/),[Jersey](http://jersey.java.net), [Jackson](http://jackson.codehaus.org/), [JDBI](http://www.jdbi.org/), [slf4j](http://www.slf4j.org/), etc.). Other external libraries used include: [Atmosphere](http://async-io.org/) (for websockets). A [MySQL](http://www.mysql.com/) server is required for the data storage.

The build system is [Maven](http://maven.apache.org/), allowing automatic dependency management for all of the included 3rd party libraries.

To build the engine from the _/engine_ directory simply:

`$ mvn package`

This will create the server in a self-contained .jar file _/engine/target/engine-1.0-SNAPSHOT-shaded.jar_

To run this server:

`$ ./runJar.sh`

This Wiki also contains a breakdown of the [[codebase]]

There should now be an HTTP server running on port 8080. Visiting this with a web browser should confirm it.
From here you may authenticate using OpenID or a username/password combination.

# Interacting with the engine

All entities in the SicsthSense system follow a RESTful resource orientated architecture. For example user 1 may be accessed from the URL:
`http://HOSTNAME:8080/users/1`

!(Resource)[https://f.cloud.github.com/assets/4448829/1121398/588e78cc-1ac0-11e3-8cf0-ad381df6b790.png]

The engine will then return a JSON representation of the user.

Similarly, that users resources can be listed via the the URL:
`http://HOSTNAME:8080/users/1/resources`
or individual resources by appending their resource ID:
`http://HOSTNAME:8080/users/1/resources/999`

If the resource is owned by you, it is possible to modify the representation stored on the server by PUTing a new JSON representation of that resource. Alternatively a new resource may be created by POSTing a JSON representation of the new resource.

