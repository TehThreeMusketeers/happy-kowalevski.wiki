## Create Account - POST /api/v1/accounts/

### Valid JSON
```
curl -iv --raw -X POST http://localhost:8000/api/v1/accounts/ -H "Content-Type: application/json" -d '{
	"email":"sick@email.com",
	"password":"awesome",
	"first_name" :" the",
	"last_name" :" dude"
}
```
Request:
```
POST /api/v1/accounts/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 26385b86-052a-9402-97b7-80f74667c388

{
	"email":"sick@email.com",
	"password":"awesome",
	"first_name" :" the",
	"last_name" :" dude"
}
```
Response:
```
HTTP/1.1 201 Created
Server: nginx/1.11.6
Date: Thu, 01 Feb 2018 11:18:23 GMT
Content-Type: application/json
Content-Length: 317
Connection: keep-alive
X-Frame-Options: SAMEORIGIN
Allow: POST, OPTIONS
Vary: Accept

{  
   "id":"80e02468-9537-4ea6-a607-24c689340774",
   "email":"sick@email4.com",
   "first_name":"the",
   "last_name":"dude",
   "password":"pbkdf2_sha256$36000$f8AkXB1QNCqz$mzT8kvwYokF/AmHT7KIlRQqy8gk0iWMocXZ5v1oT8Xg=",
   "access_token":"17a2db8444176c8e015d5ebaca90bd05228604b5",
   "refresh_token":"840f5591da075cd5a165cba1a15b496279568efc"
}
```

### Email already in use
Request:
```
POST /api/v1/accounts HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 26385b86-052a-9402-97b7-80f74667c388

{
	"email":"sick@email.com",
	"password":"awesome",
	"first_name" :" the",
	"last_name" :" dude"
}
```
Response:
```
HTTP/1.1 400 Bad Request
Server: nginx/1.11.6
Date: Thu, 01 Feb 2018 11:16:41 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 49
Connection: keep-alive
X-Frame-Options: SAMEORIGIN
Allow: POST, OPTIONS
Vary: Accept

{  
   "error":"customer_exists",
   "ok":false,
   "code":400
}
```
### Invalid JSON
Request:
```
POST /api/v1/accounts HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: bf20408a-2f8d-06c8-a482-0cbc0efd6fbf

{
	"email":"sick@email1.com",
	"password":"awesome",
	"first_name" :" the",
	"last_name" :
}
```
Response:
```
HTTP/1.1 400 Bad Request
Server: nginx/1.11.6
Date: Thu, 01 Feb 2018 11:19:39 GMT
Content-Type: application/json
Content-Length: 87
Connection: keep-alive
X-Frame-Options: SAMEORIGIN
Allow: POST, OPTIONS
Vary: Accept

{
  "non_field_errors": [
    "JSON parse error - Expecting value: line 6 column 1 (char 103)"
  ]
}
```

### Missing JSON property
Request:
```
POST /api/v1/accounts HTTP/1.1
Host: localhost:8000
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: bf20408a-2f8d-06c8-a482-0cbc0efd6fbf

{
	"email":"sick@email1.com",
	"password":"awesome"
}
```
Response:
```
HTTP/1.1 400 Bad Request
Server: nginx/1.11.6
Date: Thu, 01 Feb 2018 11:25:38 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 49
Connection: keep-alive
X-Frame-Options: SAMEORIGIN
Allow: POST, OPTIONS
Vary: Accept

{  
   "last_name":[  
      "This field is required."
   ],
   "first_name":[  
      "This field is required."
   ]
}
```

## Login - POST /api/v1/accounts/session/

### Valid JSON

### Invalid JSON

### Missing JSON property

### Missing HTTP Basic Auth header

## Create Device Type - POST /api/v1/devices/types/

### Valid JSON

### Invalid JSON

### Missing JSON property

### Missing Auth Token Header

## Get Device Types with ID's - GET /api/v1/devices/types/

### Valid JSON

### Invalid JSON

### Missing JSON property

### Missing Auth Token Header

## Create Device - POST /api/v1/devices/

### Valid JSON

### Invalid JSON

### Missing JSON property

### Missing Auth Token Header

## Get Devices with ID's - GET /api/v1/devices/

### Valid JSON

### Invalid JSON

### Missing JSON property

### Missing Auth Token Heaer

## Get specific Device by ID - GET /api/v1/devices/{id}/

### Valid JSON

### Invalid JSON

### Missing JSON property

### Missing Auth Token Heaer