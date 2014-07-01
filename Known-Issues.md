###Open.NAT does not map port with upnp neither fails

NAT devices' mapping table is a scarce resource and that means we cannot have an infinite number of mappings. These tables have a limit, some have 10, 16, 32 and even more entries and then, the question is: how should the NAT response once the its limit is reached? Well, that's the problem, the specs do not say anything about this so, some NATs just accept the addNewPortMapping request and response with status 200 OK and for that reason the clients, like Open.NAT, have no cheap way to know about that fact.

Workaround:
Clients can verify that the new requested port mappings have been append to the mapping table by requesting the full list of port mappings and check those ports are listed.
  
This warning means that you didn't specified what to do when a NAT device is found. Open.Nat notifies about NAT device finding through the **DeviceFount event**. 

Try this:

`NatUtility.DeviceFound += (s, e)=> Console.WriteLine("yes! It found it"); `