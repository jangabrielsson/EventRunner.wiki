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
turns on the light for device 55 and 66.
 

