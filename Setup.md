A typical scene will have the following structure
```
--[[
%% properties
55 value
66 value
77 value
%% events
%% globals
counter
--]]

_version = "0.99"

--[[
-- EventRunner. Event based scheduler/device trigger handler
-- Copyright 2018 Jan Gabrielsson. All Rights Reserved.
-- Email: jan@gabrielsson.com
--]]

_sceneName ="Demo" -- Set to scene/script name
_debugLevel   = 3
_deviceTable  = "deviceTable" -- Name of json struct with configuration data (i.e. "HomeTable")

_HC2 = true
Event = {}
-- If running offline we need our own setTimeout and net.HTTPClient() and other fibaro funs...
if dofile then dofile("EventRunnerDebug.lua") end

---------------- Callbacks to user code --------------------
-- Here you declare event handlers and do other user setup tasks
function main()
    -- Read in devicetable
    local conf = json.decode(fibaro:getGlobalValue(_deviceTable))
    local dev = conf.dev
    Util.reverseMapDef(dev) -- Make device names availble for debugging

    -- Set up short variables for use in rules
    for k,v in pairs({ 
        td=dev.toilet_down,kt=dev.kitchen,ha=dev.hall,
        lr=dev.livingroom,ba=dev.back,gr=dev.game,
        ti=dev.tim,ma=dev.max,bd=dev.bedroom}) 
    do Util.defvar(k,v) end

    _setClock("t/08:00") -- When debugging off-line, you can set start hour. Obs! format...
    _setMaxTime(48) -- When debugging off-line, number of hours that the simulation should speed through...

   Event.event({type='start'},function(e)
           -- do startup tasks...
              end)

   Event.schedule("n/00:00",function(env) -- Every midnight...
         Event.post(function() fibaro:call(55,'turnOn') end, "t/sunrise") -- Turn off lamp at sunrise
         Event.post(function() fibaro:call(55,'turnOff') end, "t/sunset") -- ..and turn on lamp at sunset
    end)

   -- Optional error handler, if you want to deal with errors
   Event.event({type='error'},function(env) local e = env.event -- catch errors and print them out
      Log(LOG.ERROR,"Runtime error %s for '%s' receiving event %s",e.err,e.rule,e.event) 
    end)
end
<Rest of the framework code>
```