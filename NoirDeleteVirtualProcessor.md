# Syntax
```C
NOIR_STATUS NoirDeleteVirtualProcessor(IN CVM_HANDLE VirtualMachine,IN ULONG32 VpIndex);
```
```vb
Declare Function NoirDeleteVirtualProcessor Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger) As Integer
```

## Parameters
`VirtualMachine`
This parameter expects the handle of virtual machine.

`VpIndex`
This parameter expects the index value of the virtual processor in the virtual machine.

## Return Value
The `NoirDeleteVirtualProcessor` function either returns NOIR_SUCCESS or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | Deletion of virtual processor is successful. |
| NOIR_UNSUCCESSFUL | The library is not connected to the NoirVisor Driver. Either you did not initialize the library, or the NoirVisor driver is not loaded. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_NOT_IMPLEMENTED | Your processor supports hardware-accelerated virtualization. However, the Customizable VM feature is not implemented for this processor. |
| NOIR_UNKNOWN_PROCESSOR | Your processor is manufactured by a rare vendor that NoirVisor does not know what kind of virtualization technology it provides.|

# Remarks
The `NoirDeleteVirtualProcessor` function deletes an already-created virtual processor. \
If a virtual machine is deleted, all underlying virtual processors are deleted alongside with it. In other words, if you are going to delete a virtual machine, you don't have to call this function to delete all created virtual processors, in that they will be deleted during virtual machine deletion.