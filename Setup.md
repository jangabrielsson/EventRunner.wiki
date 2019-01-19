This is a note on installing the EventRunner framework.
 
First, I really recommend setting up an IDE off-line on a PC/Mac to test and debug scenes created with the framework before deploying them on the HC2.

* I recommend ZeroBrane Studio. It's free and cross platform. I guess that any other IDE with support for Lua would work.

* Download and install Lualibs with Fibaro/JSON APIs. The link also has a tutorial how to setup ZeroBrane. The "library" files may need to go in special directories for your IDE/Lua installation.

* Download 'EventRunner.lua', 'EventRunnerDebug.lua', ’example_rules.lua', and ’globals.data’ and and put them in your working directory. Or download the whole repository. Be aware that the version number in the EventRunner.lua file and the EventRunnerDebug.lua must be the same or it will complain. This may occur if I update the files but you have old scenes based on earlier version of the framework. 
Fire up the IDE and load 'EventRunner.lua' and run it. It is setup to run test examples from the 'example_rules.lua' file (Note! it depends on the HomeTable definition in ’globals.data’). 
* Play around with enabling other scenarios in that file.

 
There are a few variables in the beginning of the 'EventRunner.lua' file that affect the execution.
*   _sceneName = "AutoLight". Set to the name of your scene, ex "AutoLight". It's printed as a part of the start-up message.
*   _deviceTable = "devicemap". Not mandatory, but good practice to give a name to your HomeTable global. Allows you to code like HT = json.decode(fibaro:getGlobalValue(_deviceTable))
*   _ruleLogLength = 80. When logging, truncate printout.
*   _HueIP = "192.168.1.153". Set to Hue bridge IP. If set to nil will not start Hue system.
*   _HueUserName="xyz". Set to Hue user name. 
*   _myNodeRed = "http://192.168.1.50:1880/eventrunner" . Not mandatory, Ex. used for Event.postRemote(_myNodeRed,{type='test})
Th﻿en there are some variables that only affect the FrameWork when running offline.
*   _GUI = false. Open WX GUI for event triggers, Requires Lua 5.1 in ZBS
*   _SPEEDTIME = 24*36. Offline only, Speed through X hours, set to false will run in real-time. Very convenient for debugging schedulers running over days... Ex. 24*7 will speed through 1 week.
*   _EVENTSERVER = true. Starts port on 6872 listening for incoming events (Node-red, HC2 etc)
*  _REMOTE=false. If set to true will use FibaroSceneAPI to call functions on HC2, else emulate them locally...
* hc2_user. HC2 credentials, used for api.x/FibaroSceneAPI calls
* hc2_pwd. HC2 credentials, used for api.x/FibaroSceneAPI calls
* hc2_ip. ip address to HC2, used for api.x/FibaroSceneAPI calls
 
There is also a _debugFlags table where logging of various subsystems in the framework can be turned on
 _debugFlags = {post=true,invoke=false,eventserver=true,triggers=false,dailys=false,timers=false,rule=false,ruleTrue=false,fibaro=true,fibaroGet=false,fibaroSet=false,sysTimers=false, scene=true }
 
The EventRunnerDebug.lua file is included in the framework but is only included if running off-line as HC2 doesn't support 'dofile'. However, this is the point as the file contains HC2 functions needed for off-line running. Like 'setTimeout', 'net.HTTPClient' etc, and implementations of fibaro:* functions.
 
The default EventRunner scene will have the below structure (for EventRunner.lua, EventRunnerLite is slightly different)First off I really recommend setting up an IDE off-line on a PC/Mac to test and debug scenes created with the framework before deploying them on the HC2.
* I recommend ZeroBrane Studio. It's free and cross platform. I guess that any other would work.
* Download and install [Lualibs](https://forum.fibaro.com/topic/24319-tutorial-zerobrane-usage-lua-coding/) with Fibaro/JSON APIs. The link also has a tutorial how to setup ZeroBrane.
* Download '[EventRunner.lua](https://github.com/jangabrielsson/EventRunner/blob/master/EventRunner.lua)', '[EventRunnerDebug.lua](https://github.com/jangabrielsson/EventRunner/blob/master/EventRunnerDebug.lua)', ’[example_rules.lua](https://github.com/jangabrielsson/EventRunner/blob/master/example_rules.lua)', and ’[devicemap.data](https://github.com/jangabrielsson/EventRunner/blob/master/devicemap.data)’ and and put them in your working directory
* Fire up the IDE and load 'EventRunner.lua' and run it. It is setup to run test examples from the 'example_rules.lua' file (Note! it depends on the HomeTable definition in ’[devicemap.data](https://github.com/jangabrielsson/EventRunner/blob/master/devicemap.data)’). Play around with enabling other scenarios in that file.

There are a few variables in the 'EventRunner.lua' that affect the execution.
* _sceneName. Set to the name of the script/scene. Only used for debug output when scene starts.
* _debugLevel. 1=sparse output, 4=log everything
* _deviceTable. Name of the fibaro global holding your json device table. Only used by your own code to read in data.

In 'EventRunnerDebug.lua' there are some more important variables. Note that EventRunnerDebug.lua is only included if running off-line as HC2 doesn't support 'dofile'. However, this is the point as the file only contain code for off-line running. Like 'setTimeout', 'net.HTTPClient' etc, and implementations of fibaro:* functions.
* _REMOTE. If set to true will use FibaroSceneAPI to call functions on HC2, else emulate them locally...
* _MEM. If true adds memory usage info to log output.
* _SPEEDTIME. If nil will run the clock in normal speed. If set to number of hours will speed through that many hours. Very convenient for debugging schedulers running over days... Ex. 24*7 will speed through 1 week.
* _GUI. If true starts a GUI based on wxwidgets. Allows to start/stop the scene and set speedtime/realtime flags. Also allows to post events to the scene. Very convenient when debugging scenes. Posting events only makes sense if not running with _SPEEDTIME. Zerobrane can only run wxwidgets with Lua 5.1 for now, so need to set the interpreter to 5.1.
* __fibaroSceneId. Set to scene ID. On the HC2 this variable is defined to the current scene's ID
* hc2_user. HC2 credentials, used for api.x/FibaroSceneAPI calls
* hc2_pwd. HC2 credentials, used for api.x/FibaroSceneAPI calls
* hc2_ip. ip address to HC2, used for api.x/FibaroSceneAPI calls        

A typical scene will have the below structure (using the basic Event.* API)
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

    _setClock("t/08:00") -- When debugging off-line, you can set start hour. Obs! format...
    _setMaxTime(48) -- When debugging off-line, number of hours that the simulation should speed through...

   Event.event({type='start'},function(e)
           -- do startup tasks...
              end)

   -- Define some Event handlers...
   Event.schedule("n/00:00",function(env) -- Every midnight...
         Event.post(function() fibaro:call(dev.back.lamp,'turnOn') end, "t/sunrise") -- Turn off lamp at sunrise
         Event.post(function() fibaro:call(dev.back.lamp,'turnOff') end, "t/sunset") -- ..and turn on lamp at sunset
    end)

   -- ...or use the Rule syntax
   Util.defvars(dev)
   Rule.eval("@sunrise => back.lamp:on")
   Rule.eval("@sunset => back.lamp:off")

   -- Optional error handler, if you want to deal with errors
   Event.event({type='error'},function(env) local e = env.event -- catch errors and print them out
      Log(LOG.ERROR,"Runtime error %s for '%s' receiving event %s",e.err,e.rule,e.event) 
    end)
end
<Rest of the framework code>
```
The user defined event handlers or rules goes in the main function in the beginning of the file.   

A lot of design has gone into being able to run the framework on a PC/Mac for debugging and make it behave as on the HC2. It saves a lot of time and improves the chance that the HC2 will stay up. With _REMOTE set to true the rules will call fibaro functions via the API so lamps are turned on/off etc. Be aware though that if running on _speedtime, lamps will flicker…    

So, debug the rules on a PC/Mac and when they behave as expected copy the framework/scene to the HC2 and test it out there. However, it is not possible to speed timers on the HC2.   
The framework makes heavy use of ‘setTimeout’ and I have a feeling that the HC2 not always behave well when stopping/restarting a scene with many active timers… just a feeling, but better be safe. I’m running on 4.160 and my HC2 has 63 days uptime…