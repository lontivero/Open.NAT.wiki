#### TraceSource

 The [TraceSource](http://msdn.microsoft.com/en-us/library/vstudio/system.diagnostics.tracesource) instance used for debugging and [Troubleshooting](https://github.com/lontivero/Open.Nat/wiki/Troubleshooting)

_C# code_

```c#
    NatUtility.TraceSource.Switch.Level = SourceLevels.Verbose;
    NatUtility.TraceSource.Listeners.Add(new ConsoleListener());
    
```


> At least one trace listener has to be added to the Listeners collection if a trace is required; if no listener is added there will no be tracing to analyse. 


> Open.NAT only supports SourceLevels.Verbose, SourceLevels.Error, SourceLevels.Warning and SourceLevels.Information. 


---
#### StartDiscovery

 Starts the discovery process. 


> Once started, it continues searching for NAT devices and never stops. It has to be stopped invoking [StopDiscovery](NatUtility.StopDiscovery). It is a good idea to let it run for a couple of seconds before to stop it. 



---
#### StopDiscovery

 Stops the discovery process. 



> Stopping the discovery process that no new attempts to search NAT devices will be performed by Open.NAT. However if once stopped, a NAT responses to a previous discovery request, that response is processed. It means after stopping discovery, it is possible to have a DeviceFound evented. 



---
#### ReleaseAll

 Release all ports opened by Open.NAT 



---
#### ReleaseOnShutdown

 Specifies if ports opened by Open.NAT should be closed as part of the process shutdown. Default: true 



---
#### DiscoveryTimeout


_ArgumentOutOfRangeException_: 

---
#### DeviceFound

 Occurs when a NAT device able to manage ports is found. 

_C# code_

```c#
    NatUtility.DeviceFound += (s, e)=>
        Console.WriteLine("Found. Ext IP {0}", await e.Device.GetExternalIPAsync());
    
```


> Currently Open.Nat is able to discover and map ports using UPNP and PMP however, those protocols don't provide the same set of features. While UPNP supports ports listing, PMP doesn't. If you try to list the opened ports with a NAT-PMP device a NotSupportedException will be thrown. Developers have to handle this situations by catching them. 



> The event is raised as many times as NAT devices are found in the LAN, most of the cases there is just one however, if two or more devices are discovered, it is important to identify which one should be used, 



---
#### UnhandledException

 Occurs when occurs an exception that was not expected [](!:http://msdn.microsoft.com/en-us/library/system.unhandledexceptioneventargs(v=vs.110).aspx)

_C# code_

```c#
    NatUtility.UnhandledException += (s, e)=>
        Console.WriteLine("Houston we have a problem: {0}", e.ExceptionObject);
    
```



> This event should never be raised except for really exceptional situations and this only thrown while in the discovery stage. 



---
#### Encode(System.String)

 The message sent to discover all uPnP devices on the network 

Returns: 

---

