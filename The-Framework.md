
## The framework
The Runic framework is designed around user interactions. It supports a data-driven model of testing. 
Performing functions in the system produces data, and potentially back-end state, which can be surfaced and used in subsequent functions.

The framework designs tests that execute series of functions, and produce and store information as "runes". Some functions will require runes from other functions, and can retrieve them from the rune database. This way tests can be constructed to re-use data.  Each time a runic function finds information that might be useful to another function, or to analyse for functional acceptance, it stores it as a rune.

Functions can span across multiple pages, or APIs etc. to achieve its purpose. Some functions may also incorporate sub-functions, such as constructing a cart for an order function. The idea is to create re-usable functions that can be stringed together dynamically.

When constructing a framework, careful thought should be given to how to break up functions and how to standardise runes. Functions should be constructed to enable the most control over their actions, but also ease of integration by well-designed dependencies. Data that cannot be sourced from runes can be passed into the tests from the test data store. The test should be able to function without this input wherever possible.

### Attributes
BeforeEach - Decorates a method to be exected before each function in the class
AfterEach - Decorates a method to be exected after each function in the class
ClassInitialise - Decorates a method to be exected upon class instantiation
ClassTeardown - Decorates a method to be exected upon object disposal
Function - Decorates a method as a function. A mandatory parameter 'FunctionName' is used to identify the function.

#### TODO Attributes
MinesRune, Requires, RequiresLinkedRunes - TODO will be used to provide metadata about what runes a function creates and requires
