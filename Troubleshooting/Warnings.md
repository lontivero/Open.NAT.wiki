###There is no handler to notify about the finding!

This warning means that you didn't specified what to do when a NAT device is found. Open.Nat notifies about NAT device finding through the **DeviceFount event**. 

Try this:

`NatUtility.DeviceFound += (s, e)=> Console.WriteLine("yes! It found it"); `