Open.Nat provides its own TraceSource in order to enable applications to trace the execution of the library's code and find issues.

NatUtility.TraceSource.Switch.Level = SourceLevels.Information;
NatUtility.TraceSource.Listeners.Add(new ColorConsoleListener());