## Events system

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
 