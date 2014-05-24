# NatDevice

 Represents a NAT device and provides access to the operation set that allows open (forward) ports, close ports and get the externa (visible) IP address. 



---
##### CreatePortMapAsync(Open.Nat.Mapping)

 Creates the port map asynchronous. 

|Name | Description |
|-----|------|
|mapping: |The [Mapping](Mapping) entry.|
_C# code_

```c#
    device.CreatePortMapAsync(new Mapping(Protocol.Tcp, 1700, 1600));
    
```

_MappingException_: MappingException



---
##### DeletePortMapAsync(Open.Nat.Mapping)

 Deletes a mapped port asynchronous. 

|Name | Description |
|-----|------|
|mapping: |The [Mapping](Mapping) entry.|
_C# code_

```c#
    device.DeletePortMapAsync(new Mapping(Protocol.Tcp, 1700, 1600));
    
```

_MappingException_: _[[MappingException|MappingExceptionClass]]_ is thrown with details. Common reason are:
+ Error 714: (NoSuchEntryInArray) when the is an attempt to delete a non-opened port 



---
##### GetAllMappingsAsync

 Gets all mappings asynchronous. 

Returns:  The list of all forwarded ports 

_C# code_

```c#
    var mappings = await device.GetAllMappingsAsync();
    foreach(var mapping in mappings)
    {
        Console.WriteLine(mapping)
    }
    
```

_MappingException_: MappingException



---
##### GetExternalIPAsync

 Gets the external (visible) IP address asynchronous. This is the NAT device IP address 

Returns:  The public IP addrees 

_C# code_

```c#
    Console.WriteLine("My public IP is: {0}", await device.GetExternalIPAsync());
    
```

_MappingException_: MappingException



---
##### GetSpecificMappingAsync(Open.Nat.Protocol,System.Int32)

 Gets the specified mapping asynchronous. 

|Name | Description |
|-----|------|
|protocol: |The protocol.|
|port: |The port.|

Returns:  The matching mapping 

            
