## Runner Concepts
### Standard structure of a function:

![Runic Functions](https://raw.githubusercontent.com/joshuagenders/Runic/master/images/FunctionDesign.png)


### Functions
A function will maintain state throughout it's execution. Be careful to manage memory wisely. 
This decision was made to provide the most control over execution to the test as possible.
Functions are used as steps as part of a flow.
 
### Flows
Flows are groups of functions which can be executed by a Runic agent. A flow could be a single repeating function or a complex series of functions.
By default steps are executed in order, but an additional flag can be set to jump to a new step by step name, returned as a string from the function itself.
Thread patterns are implemented as scheduled updates to the thread level of flows.

### Thread Patterns
There are three supported types of thread pattern:
 * Constant Thread Patterns - Maintains a consistent thread level throughout the test
 * Gradual Thread Patterns - Thread pattern allows for an optional ramp up and ramp down in thread level
 * Graph Thread Patterns - Thread pattern that allows mapped points of thread levels, allowing thread levels to follow any pattern desired

### The Agent 
The Agent is responsible for executing the functions or tests. The agent loads the required executables dynamically. The agent also reports all timing related statistics to graphite. The agent executes functions or tests based on messages received from a controller. Agents support multiple threads, however a test dll will only be loaded once.
