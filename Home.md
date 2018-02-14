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

`POST /api/v1/devices/types/` - creates a DeviceType (any user at the moment, won't be in future)

`GET /api/v1/devices/types/` - gets a list of DeviceTypes 

## To implement this sprint

✓ `POST /api/v1/devices/` - Add flashing integration for given types (flash the device when devicetype selected) Need working photon... **NOT TESTED. NEED TO ADD DEVICE WITH APP**

✓ `PATCH /api/v1/devices/{id}/` - Add route & flash when deviceType changes

✓ `POST /api/v1/devices/types/` - Add functions to deviceTypes - more todo? Need working photon...

✓  ~~`GET /api/v1/accounts/particletoken/`~~ - Allow user to get access token once logged in. Added to `POST /api/v1/accounts/session/` response, now contains 'access_token'.

✓ `POST /api/v1/devices/groups/` - Endpoint to create a group of devices, should return group ID

✓ `POST /api/v1/devices/groups/types/` - Endpoint to create a type of group. This will be done by an admin

✓ `GET /api/v1/devices/groups/types/{id}/` - Endpoint to get a group type. Returns list of states & variables that group type has.

`POST /api/v1/devices/groups/{id}/triggers/` - Endpoint to create a trigger for a group

   - ✓ `GET /api/v1/devices/groups/triggers/operators/` - List of operators "<, >, =, !="
   - ~~`GET /api/v1/devices/groups/types/{id}/variables/`~~ - List of datatypes this group requires, e.g. "light, sound, temp..." Combined with GET group type (now returns a group's states and variables)

`GET /api/v1/devices/groups/{id}/triggers/{id}/description/` - Return JSON description of trigger photon uses to configure itself

✓ ~~`GET /api/v1/devices/groups/{id}/state/`~~ - Gets a group's current state, simply call GET /api/v1/devices/groups/{id} to get its state. To update state, PATCH /api/v1/devices/groups/{id}

`POST /api/v1/devices/events/` - Called by particle cloud to trigger an event

- ✓ Add simple firmware to particle cloud, modify deviceTypes entity to include link to this.

- ~~GETter to get particletoken once logged in~~

- ✓ We need groups. Create a group, photons can only belong to 1 group. (for the moment)

   - A group is created by POSTing a JSON list of photon id's, ~~and possible states for the group~~, to the endpoint, and returns an ID

   - A group can only have one trigger (ability to evaluate more than one condition will be added in future)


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
       "condition" :  
          {  
             "type":"humid",
             "operator":"=",
             "value":20,
             "valueType":"integer",
             "state" : "ARMED",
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

