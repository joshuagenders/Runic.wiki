## Runner Concepts
### Standard structure of a function:

![Runic Functions](https://raw.githubusercontent.com/joshuagenders/Runic/master/images/FunctionDesign.png)


### Functions
A function will maintain state throughout it's execution. Be careful to manage memory wisely. 
This decision was made to provide the most control over execution to the test as possible.
Functions are used as steps as part of a flow.
 
### Journeys
Journeys are groups of functions which can be executed by a Runic agent. A journey could be a single repeating function or a complex series of functions.
By default steps are executed in order, but an additional flag can be set to jump to a new step by step name, returned as a string from the function itself.