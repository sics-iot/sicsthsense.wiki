Welcome to the SicsthSense wiki!
----

This contains introductory documentation on the [[SicsthSense Engine]]. Here you can find details on how to [[install|Install-SicsthSense]], interact with and modify the code of SicsthSense.

The code is all released under the [Modified BSD License](http://en.wikipedia.org/wiki/BSD_licenses#3-clause_license_.28.22Revised_BSD_License.22.2C_.22New_BSD_License.22.2C_or_.22Modified_BSD_License.22.29), so feel free to fork and modify.

Quick Start
--
Download the code:

`git clone https://github.com/sics-iot/sicsthsense.git`

In the downloaded `sicsthense` directory, use [maven](http://maven.apache.org/) to build it:

`mvn package`

There must be an SQL server running locally, we recommend [MySQL](http://mysql.com), the database initialisation can be easily performed by applying the `buildDB.sql` file: `cat buildDB.sql | mysql -u root -p`.

Run the packaged .jar file:

`runJar.sh` or `java -jar target/engine-*-SNAPSHOT.jar server 6sense.yml`

Now you have the SicsthSense up and running!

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

![Resource](https://f.cloud.github.com/assets/4448829/1121442/51157770-1ac1-11e3-91d5-defe228d6768.png)

The engine will then return a JSON representation of the user.

Similarly, that users resources can be listed via the the URL:
`http://HOSTNAME:8080/users/1/resources`
or individual resources by appending their resource ID:
`http://HOSTNAME:8080/users/1/resources/999`

If the resource is owned by you, it is possible to modify the representation stored on the server by PUTing a new JSON representation of that resource. Alternatively a new resource may be created by POSTing a JSON representation of the new resource.

