
### deviceTypes

First, some definitions!
- Trigger description:
   - A JSON description of conditions, and associated actions for those conditions
- Trigger condition:
   - A boolean description, e.g. if (sound > 30 ) AND ( light < 10) OR ( light < 5 )
- Trigger action:
   - What to do if the Trigger condition is met. This could be a local function on the photon, or a remote API call made by the django server

Now, onto deviceTypes...    

- A device has a deviceType
- A deviceType is associated with a piece of firmware a device can be flashed with
- These pieces of firmware will contain different functions to control different things, e.g. wifi lights, kettle etc.
   - Trigger conditions can activate these functions
   - The django server knows which of these functions a given deviceType has
   - It may reject a trigger description if it contains an action calling a local function that that photon (device) does not have

### Configuration after initial particle setup

![alt-text](https://i.imgur.com/be3VIkc.jpg "Device Configuration")

- This will occur immediately after the device has been claimed on the particle cloud in the inital setup
  - There is an API endpoint to get a list of deviceTypes (GET /api/v1/devices/types/)
  - The device is added and associated with the given deviceType
- This is so the django server also knows which devices a user has, their ID's, and what deviceType they are
- The django server then makes an API call to flash the device with firmware corresponding to its deviceType


### Setting triggers!

![alt text](https://i.imgur.com/WrDC1Zl.jpg "Set device trigger")

- The trigger description will be in JSON format (see below)
- This description will be deserialized and saved with the device on the django server. It will also check any local functions called by trigger actions are available on the device it is associated with.

### Trigger Description 

Here is an example of a trigger description: 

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
   - Breaking this down into english, this is a JSON object containing: 
      - "name", this is the name of the trigger description
      - "conditions", this is an array of condition objects
         - a "condition" object has:
           - "type", this is the datatype this condition acts on, e.g. light, sound, etc.
           - "operator", this is the comparison operator, e.g. < > <= >= =
           - "value", this is the value to compare
           - "valueType", the values type (is this necessary?)
           - and EITHER:
             - another "condition" object. This indicates another condition must be evaluated before the condition is true
           - OR: 
             - an "actions" array. This is an array of "action" objects. This indicates that once the condition is true, execute these actions
             - "actions" are either local, or remote:
               - local has:
                  - "function", the name of the local function to call
                  - "params", this is an array of "params", for example
                    ```
                      {  
                         "name":"setLevel",
                         "value":30
                      }
                    ```
                     Where "name" is the parameter's name, and "value" is its value
               - remote has: 
                  - "url", this is just the URL to call
                  - "method", the http method to use,
                  - "params", another array of params, for example
                      ```
                       {  
                          "body":"Oh my god a thing happened!"
                       }
                      ```
                     but this may include headers, and other http parameters.
                     Only HTTP will be supported.



### Trigger Description Evaluation

#### Should descriptions be evaluated on the device? How will cross-device triggers work?

- Once the Django server has deserialized the JSON (sent to it from the mobile app), checked all the actions are good, and saved it with the associated device, it will forward the JSON onto the device
- This will be done by calling a function on the device, which will be exposed through the particle cloud.
- This function will take the JSON description as an argument
- This function will then use the JSON description and build a rudimentary state machine, which it will use to evaluate when conditions are met
- When a condition is met, it throws an Event with the associated Action JSON object, the trigger condition's name, and the device's ID.

### Events!

- An 'Event' in the eyes of the particle cloud, is simply a webhook:
  - The device throws an event with some data
  - The particle cloud sees this event, and calls a third party API with the associated data
  - In our case, this third party API will be an endpoint on our django server
  - This endpoint will receive the Action JSON, and the device's ID
    - This should be enough information to call any third party API's as a result of the device's event
    - It can also send a push notification to the owner's mobile app

