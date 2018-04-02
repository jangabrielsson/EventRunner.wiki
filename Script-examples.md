Examples
***
## Light auto-off in bathroom
The example below uses two sensor, one motion sensor and one door sensor. The rules turn on/off the light depending on the sensors. We use the door sensor to set a variable `$inBathroom`to true when the door is closed and someone moves in the bathroom. In this way the light don't accidentally turn off if someone is still for a long time inside the bathroom...
We also set the variable to true if someone close the door just after (< 3 secs) the movement sensor is breached. TYpical case is to enter the bathroom (sensor breached) and then shortly after close the door...
```
    -- helper functions
    local function post(e,t) Event.post(e,t) end
    local function prop(id,state,prop) return {type='property', deviceID=id, propertyName=prop, value=state} end
    local breach,safe=prop(dev.toilet_down.movement,1),prop(dev.toilet_down.movement,0)
    local open,close=prop(dev.toilet_down.door,1),prop(dev.toilet_down.door,0)
    -- prime the devices, door closed and sensor safe
    fibaro:call(dev.toilet_down.movement,'setValue',0)
    fibaro:call(dev.toilet_down.lamp_roof,'setValue',0)

    Rule.new("for(00:10,safe($td.movement)&value($td.door)) => not($inBathroom)&off($td.lamp_roof)")
    Rule.new("breached($td.movement) => if(safe($td.door),$inBathroom=true),on($td.lamp_roof)")
    Rule.new("breached($td.door) => $inBathroom=false")
    Rule.new("safe($td.door)&(last($td.movement)<3) => $inBathroom=true")

    -- Test rules
    post(open,"t/10:00")
    post(breach,"t/10:00:02")
    post(close,"t/10:00:04")
    post(safe,"t/10:00:32")
    post(breach,"t/10:00:45")
    post(safe,"t/10:01:15")
    post(open,"t/10:20")
```