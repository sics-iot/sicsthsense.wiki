This page lists some simple ways to interact with the SicsthSense system via command line (such as with [cURL](http://curl.haxx.se/)). This behaviour can be very easily implemented in the programming language of your choice.
Examples just use **HOST** as placeholder for the hostname of the service you are using (probably either sense.sics.se or localhost if you are running your own copy). Variables are represented by all caps, e.g. USERID and RESOURCEID, they should be replaced with the class unique identifiers.

## Register a user
<pre>$ curl -X POST -H "Content-Type: application/json" \
 -d '{"username":"alice", "email":"alice@wonderland.com"}' http://HOST:8080/users</pre>
This will return the USERID of the new user.


## Register a new resource for the user
A new resource can then be registered for polling and/or posting:
<pre>$ curl -X POST -H "Content-Type: application/json" \
 -d '{"label": "resourceLabel", "polling_url":"http://datasource.com/test.json", "polling_period":100}' \
 http://HOST:8080/users/USERID/resources</pre>
This will return the RESOURCEID of the new resource. The SicsthSense engine will then proceed to poll the URL every *polling_period* seconds.

## Post some data
Post a JSON data file and have the resource automatically create corresponding parsers and output streams.
<pre>$ curl -X POST -H "Content-Type: application/json" \
 -d '{"temperature": 20.1, "humidity": 10}' http://HOST:8080/users/USERID/resources/RESOURCEID/data</pre>

This will create a parser for each JSON primitive in the first POST to the resource, and corresponding output stream. One of each for */temperature* and one of each for the */humidity*. If you would like to only parse and store a single JSON primitive, then it is best to manually create your parsers and streams. Note: once a resource has been interacted with, auto-creation of parsers/streams will not work.


Alternatively a stream can be posted to directly, without being interpreted by any parsers. This will require the use of some [[simple formatting]] for the JSON data file.
<pre>$ curl -X POST -H "Content-Type: application/json" \
 -d '{"value": 20.1, "time": 10}' http://HOST:8080/users/USERID/resources/RESOURCEID/streams/STREAMID/data</pre>

To make the posting process more efficient, a stream can be posted to using [atmosphere](https://github.com/Atmosphere/atmosphere) [websockets](http://en.wikipedia.org/wiki/WebSocket) just send the JSON to the corresponding url:
`http://HOST:8080/users/USERID/resources//RESOURCEID/streams/STREAMID/ws`
Multiple JSON datapoints can be sent through a persistent websocket, saving on resources and simplifying the posting process. 

## Retrieve data
<pre>$ curl http://HOST:8080/users/USERID/resources/RESOURCEID/streams/STREAMID/data</pre>

If a websocket is opened to the URL `http://HOST:8080/users/USERID/resources/RESOURCEID/streams/STREAMID/ws`, then the connection will stay open, delivering each JSON data point in real time. This avoid polling and gives immediate access to new data.