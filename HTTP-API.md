# Description of the HTTP API

### Health of Prana
```
GET /ping
```
Returns the health of the Prana application
*Example Request:*
```
GET /ping HTTP/1.1
```
*Example Response:*
```
HTTP/1.1 200 OK
Content-Type: text/plain

OK
```

### Dynamic Properties
```
GET /dynamicproperties?(list of property names)
```
Returns a values of the property names. If a property is not present, the value is ```null``` for that particular property.

*Example Request:*
```
GET /dynamicproperties?id=foo&id[1]=bar HTTP/1.1
```
*Example Response:*
```
HTTP/1.1 200 OK
Content-Type: application/json

{"foo": "pipe", "bar": "baz"}
```