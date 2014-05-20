
## Methods

### CreatePortMapAsync(Open.Nat.Mapping) 
Creates the port map asynchronous. 

**Parameters**:

* _mapping_: The [[Mapping|Mapping Class]] entry.

**Example**

    device.CreatePortMapAsync(new Mapping(Protocol.Tcp, 1700, 1600));
            

**Exceptions**: _[[MappingException|MappingExceptionClass]]_



### DeletePortMapAsync(Open.Nat.Mapping) 
Deletes a mapped port asynchronous. 

**Parameters**:

* _mapping_: The [[Mapping|Mapping Class]] entry.


**Example**

    device.DeletePortMapAsync(new Mapping(Protocol.Tcp, 1700, 1600));
            

**Exceptions**: _[[MappingException|MappingExceptionClass]]_


### GetAllMappingsAsync 
Gets all mappings asynchronous. 

**Returns:** 
The list of all forwarded ports
            

**Example**

    var mappings = await device.GetAllMappingsAsync();
    foreach(var mapping in mappings)
    {
        Console.WriteLine(mapping)
    }
            

**Exceptions**: _[[MappingException|MappingExceptionClass]]_


### GetExternalIPAsync 
Gets the external (visible) IP address asynchronous. This is the NAT device IP address 

**Returns**: 
The public IP addrees
            

**Example**

    Console.WriteLine("My public IP is: {0}", await device.GetExternalIPAsync());
            

**Exceptions**: _[[MappingException|MappingExceptionClass]]_



### GetSpecificMappingAsync(Open.Nat.Protocol,System.Int32) 
Gets the specified mapping asynchronous. 

**Parameters**

* _protocol_: The protocol.
* _port_: The port.

**Returns**: 
The matching mapping
            
