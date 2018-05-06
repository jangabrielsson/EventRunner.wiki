

![](https://github.com/jangabrielsson/EventRunner/blob/master/Events_101.png)
The script rules are compiled to a simple stack based 'byte-code'. The advantage is that the byte-code loop is linear/flat allowing the execution of the code to be paused at anytime (code is just an array of instructions). A traditional recursive code interpreter over some tree-structure is tricker to suspend. This is used by script functions like 'wait' and 'for' to suspend the code execution and setup a timer to be able to later resume executing the code where it left off. The interpretation of the byte-code in general is surprisingly fast.  

"a=8*b+10" translates to
```
['push',8],['var',"b"],['*'/2],['push',10],['+'/2],['setVar'/1,"a"]
```
It does some simple compile-time optimisations, like folding constants arithmetic expression.
 
