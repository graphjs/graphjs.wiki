> $ http -f POST 83.149.67.212:1337/actor param1=123456

```
HTTP/1.1 200 OK
Content-Length: 34
Content-Type: application/json
Server: PhoNetworks
Server-Version: 1.1.0
X-Powered-By: React/alpha

"40a26c0123394d50879fbbb4cabb7708"
```


or by:

```javascript
var phonetworks = require('pho-js-client');
var api = new phonetworks.DefaultApi();
var callback = function(error, data, response) { console.log(data); };
api.makeActor({param1: "cokgizli"}, callback);
```