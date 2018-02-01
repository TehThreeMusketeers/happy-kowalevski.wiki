Welcome to the happy-kowalevski wiki!


This is a fork of the Seedstars django-redux app, which we will be using as a start point to create our managing server to plug into the particle cloud, using two-legged authentication.

![Initial photon setup control flow](https://i.imgur.com/R8gFKq4.png)

## Currently tested routes
`POST /api/v1/accounts/` - creates an account
    - Fails with an error if the wrong content type is passed (issue created)

`POST /api/v1/accounts/session/` - logs in. Be sure to use the HTTP Basic Auth header here

--- all following endpoints require the Authorization header with Token ---

`POST /api/v1/devices/` - creates a device for the currently logged in user

`GET /api/v1/devices/` - gets a list of the users's devices

`GET /api/v1/devices/{id}/` - gets a specific device

`POST /api/v1/devices/types/` - creates a DeviceType (global at the moment, won't be in future)

`GET /api/v1/devices/types/` - gets a list of DeviceTypes 
