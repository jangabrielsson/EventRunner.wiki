Examples
***
## Warning if door is open
This example checks if a door is open for 10min and then sends push messages every 10min for five times
```Lua
Rule.eval("for(00:10,not(safe($hall.door))) => send($user.jan.phone,log('Door open %s min',repeat(5)*10))")
```
'for' takes a `<time>` that the second argument (condition) should be true. In this case `not(safe($hall.door))`.  
The first time that the rule triggers (because $hall.door changes state), if the conditions is true, then `for` returns false but starts a timer that when expired runs the rule again. If true then, `for` returns true and the action is run.
The `repeat` function resets the timer for the `for` so that that it will run again. In this case after 10min. `repeat` takes an argument of how many times it should repeat. Every time the timer expires a counter is incremented and compared to the argument to `repeat`. `repeat` also returns the current counter value.
***
## Light auto-off in bathroom
The example below uses two sensor, one motion sensor and one door sensor. The rules turn on/off the light depending on the sensors. We use the door sensor to set a variable `$inBathroom`to true when the door is closed and someone moves in the bathroom. In this way the light don't accidentally turn off if someone is still for a long time inside the bathroom...
We also set the variable to true if someone close the door just after (< 3 secs) the movement sensor is breached. Typical case is to enter the bathroom (sensor breached) and then shortly after close the door...
```Lua
Rule.eval("for(00:10,safe($td.movement)&trigger($td.door)) => not($inBathroom)&off($td.lamp_roof)")
Rule.eval("breached($td.movement) => if(safe($td.door),$inBathroom=true),on($td.lamp_roof)")
Rule.eval("breached($td.door) => $inBathroom=false")
Rule.eval("safe($td.door)&(last($td.movement)<3) => $inBathroom=true")

-- Test rules
-- helper functions
local function post(e,t) Event.post(e,t) end
local function prop(id,state,prop) return {type='property', deviceID=id, propertyName=prop, value=state} end
local breach,safe=prop(dev.toilet_down.movement,1),prop(dev.toilet_down.movement,0)
local open,close=prop(dev.toilet_down.door,1),prop(dev.toilet_down.door,0)
-- prime the devices, door closed and sensor safe
fibaro:call(dev.toilet_down.movement,'setValue',0)
fibaro:call(dev.toilet_down.lamp_roof,'setValue',0)
-- Simulate events
post(open,"t/10:00") -- open door
post(breach,"t/10:00:02") -- breach sensor
post(close,"t/10:00:04") -- close door, $inBathroom will be set to true
post(safe,"t/10:00:32") -- sensor safe after 30s
post(breach,"t/10:00:45") -- sensor breached again
post(safe,"t/10:01:15") -- sensor safe, light not turned off because $inBathroom==true
post(open,"t/10:20") -- door opens, light will be turned off in 10min
```
First rule says that the movement sensor should be safe for 10min, and then if the $inBathroom is false, turn off the lamp. We also include `trigger($td.door)` in the for test. `trigger` always returns a value that is not false, so that makes that rule trigger when the door changes state.  

Second rule turns on the light if the sensor is breached. It also sets $inBathroom to true if the door is closed.  

Third rule sets $inBathroom to false if door is opened. We don't know if someone leaves.  

Fourth rule sets $inBathroom to true if door is closed within 3 seconds from sensor being breached.
***
## Turning of lights at Earth hour
Rule that schedules events 4 years into the future to turn off light at EarthHour...
```Lua
    Rule.eval("$lights={$td.lamp_roof,$lr.lamp_roof_sofa}",true)
    Rule.eval("$earthDates={2019/3/30/20:30,2020/3/28/20:30,2021/3/27/20:30,2022/2/26/20:30}",true)
    Rule.eval("dolist($v,$earthDates,post(#earthHour,$v))",true)
    Rule.eval([[#earthHour{} =>
              debug(true);$states={};
              dolist($v,$lights,add($states,{id=$v,value=value($v)}));
              off($lights);
              post(#earthHourOff,+/01:00)]])
    Rule.eval("#earthHourOff => dolist($v,$states,setValue($v.id,$v.value))")
```