![Runic](https://raw.githubusercontent.com/joshuagenders/Runic/master/images/runic_logo_2.png)

Runic will be a test lab and framework for running distributed automated tests. The tool is designed to support functional and performance tests.
## Concepts
### Runes
Quite often when test against a system we want to generate load in particular parts of an application, but also want to execute functional paths.
This can be difficult when each component of the system under test requires state or data from other parts of the system. 
Normally, a functional flow will move through each part of the application; control of the ratio of load applied to the system becomes more difficult in this model.
Runes are designed to help mitigate this issue, by promoting modular functions which can share data. A rune is the result of an action executed against the SUT.
The rune is stored and can be re-used later by other functions. In this model you could for example re-use logins and control the exact number of users dynamically.

This model flips test architecture on its side. The model is best suited to architectures where transactional state is flexible or minimal such as microservice architecture.
Using this framework you have complete control over the amount of load on each individual component of the system, but you can also simulate functional flows through the system by capturing and reusing state obtained by performing actions in the system under test.

## Goals
What I want to achieve:
 - Make it easier
   - Build out a polished framework where the engineer can not only create tests efficiently, but also use the framework to perform exploratory testing.
 - Fine grained control
   - Create, alter and schedule tests real-time
   - Control test data feeds real-time
 - A synthetic user generation framework
   - Able to simulate real system interactions
   - Promote modular and flexible test design to enhance code re-use, maintainability
 - Is highly-scalable
   - Dockerized and performant
 - Support Continuous Testing
   - Enabling real-time feedback loops for functional and non-functional attributes
 - Flexible
   - Tests written in .NET core, meaning tests have the control to exercise the SUT at many levels

Principles:
  - Continuous testing
  - Modular test design
  - Data driven testing
  - Robust and flexible tests
