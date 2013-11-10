## Register a user
<pre>curl -XPOST -H "Content-Type: application/json" 
-d '{"username":"alice", "email":"alice@wonderland.com"}' http://localhost:8080/users</pre>

## Register a new resource for the user

`curl -XPOST -H "Content-Type: application/json" 
-d '{"label": resourceLabel, "polling_url":"http://130.238.8.151:8888/test.json", "polling_period":0}' http://localhost:8080/users/USERID` 



## Post a data
Post a JSON data file and have the resource automatically create corresponding parsers and output streams.


## Retrieve data