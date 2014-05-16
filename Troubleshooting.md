The Open.Nat solution includes the Open.Nat.ConsoleTest project that can be used for Troubleshooting. Just download the code and run it.

![Output Example](https://www.dropbox.com/s/ahjs22we62got00/Captura%20de%20pantalla%202014-05-15%2002.51.00.png) 

Open.Nat provides its own TraceSource in order to enable applications to trace the execution of the library's code and find issues.


 To enable the tracing you can add the following two lines of code:

```c#
NatUtility.TraceSource.Switch.Level = SourceLevels.Verbose;
NatUtility.TraceSource.Listeners.Add(new ConsoleListener());
```

The first line specifies the tracing level to use and the levels used by Open.Nat are: Verbose, Error, Warning and Information. You should set it to Information first and switch to Verbose if erros occur.

 
```c#
NatUtility.TraceSource.Switch.Level = SourceLevels.Information;
NatUtility.TraceSource.Listeners.Add(new ColorConsoleListener());

NatUtility.DeviceFound += (sender, args) => {
    Console.WriteLine("It got it!!");
    var ip = await device.GetExternalIPAsync();
    Console.WriteLine("The external IP Address is: " + ip);
};

NatUtility.Initialize();
NatUtility.StartDiscovery();
```