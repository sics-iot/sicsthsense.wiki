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