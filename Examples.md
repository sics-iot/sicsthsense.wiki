This page lists some simple ways to interact with the SicsthSense system via command line (such as with [cURL](http://curl.haxx.se/)). This behaviour can be very easily implemented in the programming language of your choice.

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

Alternatively a stream can be posted to directly, without being interpreted by any parsers. This will require the use of some [[simple formatting]] for the JSON data file.
<pre>$ curl -XPOST -H "Content-Type: application/json" \
 -d '{"value": 20.1, "time": 10}' http://localhost:8080/users/USERID/resources/RESOURCEID/streams/STREAMID/data</pre>

To make the posting process more efficient, a stream can be posted to using [atmosphere](https://github.com/Atmosphere/atmosphere) [websockets](http://en.wikipedia.org/wiki/WebSocket) just send the JSON to the corresponding url:
`http://localhost:8080/users/USERID/resources//RESOURCEID/streams/STREAMID/ws`

## Retrieve data
<pre>$ curl http://localhost:8080/users/1/resources/1/streams/1/data</pre>