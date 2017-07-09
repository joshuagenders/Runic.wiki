## Initial Setup

 * Set up Runic Framework as a local NuGet package using [NuGet package manager](https://docs.microsoft.com/en-us/nuget/tools/package-manager-ui#package-sources) as it has not yet been published.

 * Decide which implementation to use. There are multiple ways to build, deploy and control the agents. The Runic Framework is designed to provide a core framework, so decide on an implementation of interfaces. You will likely need to write some code around the framework to suit your needs. See the [wiki](https://github.com/joshuagenders/Runic/wiki/Implementing-the-Core-Interfaces) for more details. 
If you want a quick start with a single agent, use the Runic.Agent.Standalone implementation to begin with.


Eventually I hope to provide an implementation that will run fully featured entirely in containers, that can handle large enterprise scale load, performance and functional testing and synthetic user monitoring.