# Rune Queries
Rune Queries are used to query a rune datastore via an IRuneClient implementation.

## Desired implementation
Runes are stored and retrieved by the RuneName attribute.
Runes can be queried on their property values by populating the RequiredProperties dictionary.
The key is the property name. Nested properties can be delimited using a period.
E.g. MyObject.Property.Subproperty
Lists can be referenced using square brackets.
E.g. MyObject.MyList[0].MyProperty
Where the square brackets are ommited, the IRuneClient should return a positive match where any item in the list matches the property value. This may require extensive searching for lists within lists.

### Linked Runes
Sometimes a function may require a rune that has other associated runes, similar to a join in relational database terms.
A function can specify linked runes, which will only return runes where there are runes matching an additional set of rune queries.
E.g. A function may require a homepage rune that has a login rune linked to it. In this case, an additional linked rune query can be provided to the rune client by populating the RequiredLinks property. 
Here is an example implementation:
```
var runeQuery = new RuneQuery()
{
    RuneName = "HomepageRune",
    RequiredLinks = new List<RuneQuery>()
    {
        new RuneQuery()
        {
            RuneName = "LoginRune",
            //Both the HomepageRune and LoginRune must have the property ClientId
            ClientId = "{ClientId}"
            //or for example
            SessionCookie = "{SessionCookie}"
        }
    }
}
```

### The RuneQuery model
```
    public class RuneQuery
    {
        public Dictionary<string, string> RequiredProperties { get; set; }
        public string RuneName { get; set; }
        public List<RuneQuery> RequiredLinks { get; set; }
        public Rune Result { get; set; }
    }
```