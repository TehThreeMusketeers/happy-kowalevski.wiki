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

## Roadmap

- From last sprint:
  - Add ability to fetch particle access token once logged in
  - Add ability to refresh particle access token once logged in (not urgent)
- For this sprint:
  - Provide the user with a mechanism for expressing trigger conditions:
    - This means having some way to generate the JSON (below) from some UI, for a device
  - Provide a mechanism for writing trigger descriptions to the database:
    - This means having an endpoint to create trigger conditions for a device, and deserializing the JSON to a database
  - Provide a mechanism that allows the control of actuators based on pre-configured trigger conditions
    - This means having a function on the device which allows the control of an item e.g. a wifi light, exposed on the particle cloud, which the django server can call. 

- Add event system, and historical data
  - Add integration to flash code onto a device once a specific deviceType has been selected.
  - Add 'ExposedVariables' to 'deviceTypes' object. These will only be used for historical data.
  - For each device of given type, we want to poll exposed variables every 15 minutes and store the result
  - We need a list of conditions for a given device
    - Add 'DeviceCondition' objects, which will have an owning device.
    - A DeviceCondition and associated Action will be deserialized from the following JSON
    ```
    {  
       "name":"TriggerName",
       "conditions":[  
          {  
             "type":"sound",
             "operator":"<",
             "value":30,
             "valueType":"integer",
             "condition":{  
                "type":"light",
                "operator":">=",
                "value":20,
                "valueType":"integer",
                "actions":[  
                   {  
                      "url":"http://twitter.com/api/send/my/tweet",
                      "method":"post",
                      "params":[  
                         {  
                            "body":"Oh my god a thing happened!"
                         }
                      ]
                   },
                   {  
                      "function":"turnOnFan",
                      "params":[  
                         {  
                            "name":"setLevel",
                            "value":30
                         }
                      ]
                   }
                ]
             }
          },
          {  
             "type":"humid",
             "operator":"=",
             "value":20,
             "valueType":"integer",
             "actions":[  
                {  
                   "url":"http://twitter.com/api/send/my/tweet",
                   "method":"post",
                   "params":[  
                      {  
                         "body":"Oh my god a thing happened!"
                      }
                   ]
                },
                {  
                   "function":"turnOnFan",
                   "params":[  
                      {  
                         "name":"setLevel",
                         "value":30
                      }
                   ]
                }
             ]
          }
       ]
    }

    ```
    - When a DeviceCondition is met, its associated action needs to be executed
      - The photon will fire an event with the JSON Action - of associated condition - it was initially configured with. 
      - The photon itself will handle any local actions (i.e. call local functions)
      - This event will include the device's ID
      - The particle cloud will then call an endpoint on the django server that will handle the event
      - The django server will go through all actions in the list and make the appropriate calls.

- Monitor third party APIs
  - A user should be able to select public data streams, e.g. twitter, to act as triggers
    - This is simpler conceptually
      - The django server will have a list of PublicConditions with associated actions
      - A PublicCondition will have a similar structure to the DeviceCondition. It will be user specific. And have a list of associated devices.
      - When a PublicCondition is met, its associated Action or Actions will be executed 
        - These will just be pointers to functions on the devices associated with it.

