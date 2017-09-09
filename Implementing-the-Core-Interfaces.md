## Implementing the runner

#### IRuneClient
The IRuneClient is used to store and query runes. Runes are queried by functions whenever state is required to perform that function.
The implementation of the rune client decides how runes will be stored, and how runes will be served to functions based on the query provided by the function.
Possible implementations are using queues or in memory storage.
Some factors to consider are:
 * TTL on runes (to avoid stale state)
 * Exclusivity of rune use (to avoid duplicate use of state)
 * Efficiency of the rune querying implementation (for performance)
```
    public interface IRuneClient
    {
        Task<RuneQuery> RetrieveRunes(RuneQuery query);
        Task SendRunes<T>(params T[] runes) where T : Rune;
    }
```

##### Note
The  IRuneClient implementation is injected into the function assemblies wherever a public static property is found.

#### IPluginProvider
The IPluginProvider is used to retrieve function dlls. 
If the assembly dlls are already available to the plugin manager, then the RetrieveSourceDll method does not need to do anything. 
The GetFilepath should return the filepath of the function dll based on the key provided.
```
    public interface IPluginProvider
    {
        void RetrieveSourceDll(string key);
        string GetFilepath(string key);
    }
``` 

TODO..