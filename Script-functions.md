* `$<var>`. User defined variables. If a variable doesn't exists, it is created when first assigned. Ex. `$a=42, print($a)`
* `!<global>`. References to global 'Fibaro' variables. Ex. `!TimeOfDay='Night'` = `fibaro:setGlobal('TimeOfDay','Night')`
* `DD:DD[:DD]`. Time constant. Ex. `00:10` = 60*10 seconds, `10:05:30` = 3600*10+5*60+30 seconds.
* `midnight`. Constant for os.time() for last midnight
* `sunset`,`sunrise`. Constant for seconds to sunset orsunrise from midnight
* `now`. Constant for seconds since midnight to now. E.g. os.time()-midnight
* `env`. Constant containing the current environment. Ex. `env.event.type=='property'`
* `not`. Function for logical negation. Ex. `not(true)`
* `&`. Operator for logical AND. Ex. `true & true´
* `|`. Operator for logical OR. Ex. `true | false´
* `if`. If-then-else. Ex. `if($a>6,$a=$a+1,$a=$a+2)`
* `+`,`-`,`*`,`/`. Mathematical operators. Ex. `55+66-7*3/2`
* `>`,`<`,`>=`,`<=`,`~=`,`==`. Logical operators for comparision. Ex. `56 >= 44`
* `progn`.
* `frm`.
* `log`.
* `print`.
* `tjson`.
* `osdate`.
* `ostime`.
* `daily`.
* `last`.
* `on`.
* `isOn`.
* `off`.
* `isOff`.
* `toggle`.
* `power`.
* `lux`.
* `value`.
* `label`.
* `send`.
* `press`.
* `scene`.
* `post`.
* `safe`.
* `breached`.
* `manual`.
* `betw`.
* `once`.
* `for`.
* `repeat`.
* `%<fun>`. 
