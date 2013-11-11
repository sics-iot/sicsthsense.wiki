This page lists some simple ways to interact with the SicsthSense system via command line (such as with [[curl]]). This behaviour can be very easily implemented in the programming language of your choice.

## Register a user
<pre>$ curl -X POST -H "Content-Type: application/json" \
 -d '{"username":"alice", "email":"alice@wonderland.com"}' http://localhost:8080/users</pre>
This will return the USERID of the new user.


## Register a new resource for the user
A new resource can then be registered for polling and/or posting:
<pre>$ curl -X POST -H "Content-Type: application/json" \
 -d '{"label": "resourceLabel", "polling_url":"http://130.238.8.151:8888/test.json", "polling_period":0}' \
 http://localhost:8080/users/USERID</pre>
This will return the RESOURCEID of the new resource.

## Post some data
Post a JSON data file and have the resource automatically create corresponding parsers and output streams.
<pre>$ curl -XPOST -H "Content-Type: application/json" \
 -d '{"temperature": 20.1, "humidity": 10}' http://localhost:8080/users/USERID/resources/data</pre>

## Retrieve data
<pre>$ curl http://localhost:8080/users/1/resources/1/streams/1/data</pre>