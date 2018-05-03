Script rules comes in 3 flavors. Event pattern rules, Daily rules, and Trigger rules. Common is that they are all of the form
```
Rule.eval("<expression> => <statements>")
```
e.g. a rule contains the '=>' keyword. Rule.eval called on expressions/statements witout '=>' are just executed and returning the result. Useful for setting up values and/or give immediate commands to devices.  
Lest start with some expressions. Ex.
```
Rule.eval("2+2*3*(2+2)")
=> 26
```
From now on `Rule.eval` is excluded in the examples. 
Assume that there is a light switch/dimmer with ID 55.
```
55:on
=> true
```
turns on the light with device ID 55. `:` is an operator that on the left hand side takes an ID (number), 55 in this case, or a table of IDs, and on the right hand side takes a 'function' that retrieves or sets a device ID property.
```
{55,66}:on
```
turns on the light for device 55 and 66. Other functions available is:
* `55:isOn`, returns true if device 55 is turned on. `{55,66}:isOn` returns true if any of 55 or 66 is turned on. The logic is that if you have a room with many lights and at least one light is on in the room there is light in the room.
* `{55,66}:isAllOn`, like the above but all lamps have to be on. On a single device it behaves like `:isOn`
* `55:off`, `55:isOff`. `55:isAnyOff`, is the corresponding functions for setting/testing if devices are turned off.
* `55:value`, return the device id value property. Calls `fibaro:get(55,'value')`. `{55,66}:value` returns a table with the IDs values. Ex. `{55,66}:value => {'0','1'}`
* `55:lux`, `55:temp`, are identical to `55:value` but more descriptive if lux or temperature values are accessed. `55:safe`, `55:breached` are the same as `55:off` and `55:isOn` respective but more descriptive when dealing with sensors.
* `55:toggle`, toggle the light, if it's turned on it's turned off etc.
* `55:scene`, return the 'sceneActivation' property of a device. 
* `55:last`, return seconds since the device last changed state.
* `101:start`, and `101:stop`, start resp. stop the scene with ID 101, works with table of IDs also.  
all of the above works with tables of IDs.  
Properties X that are not recognized are sent to `fibaro:get(ID,X)`  
Some 'properties' can be set also.   
* `55:value=1`, sets the property 'value' to 1. E.g. `fibaro:call(55,'setValue','1')
* `:R`, ':G', `:B`, `:color`, `:armed`, `:W`, `:time`, are other properties with corresponding `fibaro:call(55,'setX',Y)` actions.
* `200:msg="Hello"`, push the message "Hello" to the registered phone with ID 200.
* `87:btn=2`, presses button 2 on VD with ID 87.

 

