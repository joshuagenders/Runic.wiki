## Implementing the runner
### Key Interfaces to implement
There are many interfaces to implement, and different consequences of implementation design. Some key interfaces are their purpose are detailed below.

#### IStats
The IStats interface is used to push stats about test execution to a time-series database like graphite or through a proxy like Statsd.
Implementations using the StatsN and the JustEat Statsd packages are provided in the core library.
    public interface IStatsClient
    {
        void CountPluginLoaded();
        void CountFlowAdded(string flowName);
        void CountFunctionSuccess(string functionName);
        void CountFunctionFailure(string functionName);
        void SetThreadLevel(string flowName, int threadCount);
        void CountHttpRequestSuccess(string functionName, string responseCode);
        void CountHttpRequestFailure(string functionName, string responseCode);
        void Time(string functionName, string actionName, Action actionToTime);
    }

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
The IStats and IRuneClient implementations are injected into the function assemblies wherever a public static property is found of their respective types.
 
#### IFlowManager
The flow manager is used to store and manage flow objects. The test agent invokes the flow manager whenever a new flow is requested to be started.
The flow manager could be implemented in memory or could use an external datasource like redis, dynamodb or even a web service.
```
    public interface IFlowManager
    {
        void AddUpdateFlow(Flow flow);
        Flow GetFlow(string name);
        IList<Flow> GetFlows();
    }
```

#### IDataService
The Data Service can be used to inject data into a function through communication with a datastore. This functionality can also be used to 'inject' data into a flow at runtime.
The IDataService takes a datasource ID and datasource mapping. The Datasource ID is used to identify a datastore such as a table name or queue name. 
The datasource mapping is a dictionary used to map the data from the datasource into the return object array. 
The return object array are the input parameters to a method (Runic function).
As a practice, all functions should have defaulted method parameters and handle cases where default inputs are used.
```
    public interface IDataService
    {
        object[] GetMethodParameterValues(string datasourceId, Dictionary<string, string> datasourceMapping);
    }
```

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