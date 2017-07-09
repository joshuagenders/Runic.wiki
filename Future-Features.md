# Future features
#### Possible feature: Data reservation
The data reservation function can reserve an indexed field for use until a timeout period expires or until freed by the agent. As an example use case, any time an agent wants to use a customer id exclusively, it reserves the Id. The database rune query service can then exclude any runes for that customer id from use. This is not a completely safe solution but may be a handy tool.

#### Possible feature: Registering transforms
Runic functions can have data fed to them from various sources through a single input queue, allowing real-time control of test data.
Where an appropriate rune cannot be found for a test, if a transform can be found that converts an existing rune then it will be parsed.

#### Possible feature: Data visibility
It is common that applications will require data only to be available to a user under certain circumstances, for example, authenticated users. When storing runes I may add some implementation of visibility levels. This will likely also involve restricting runes to particular users, roles, or other abstract concepts.

