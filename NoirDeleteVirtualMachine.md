# Syntax
```C
NOIR_STATUS NoirDeleteVirtualMachine(IN CVM_HANDLE VirtualMachine);
```
```vb
Declare Function NoirDeleteVirtualMachine Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects a handle to the virtual machine you are going to delete.

## Return Value
The `NoirDeleteVirtualMachine` function either returns `NOIR_SUCCESS` or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | Deletion of virtual machine is successful. |
| NOIR_UNSUCCESSFUL | The library is not connected to the NoirVisor Driver. Either you did not initialize the library, or the NoirVisor driver is not loaded. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_NOT_IMPLEMENTED | Your processor supports hardware-accelerated virtualization. However, the Customizable VM feature is not implemented for this processor. |
| NOIR_UNKNOWN_PROCESSOR | Your processor is manufactured by a rare vendor that NoirVisor does not know what kind of virtualization technology it provides. |

# Remarks
The `NoirDeleteVirtualMachine` function deletes an already-created virtual machine. \
Deletion of virtual machine would release resources occupied by the virtual machine instance (e.g: vCPUs, paging structures, TLB tags, etc.,) but virtual memory allocated for the virtual machine will not be freed. \
As a rule of thumb, albeit NoirVisor driver will automatically delete unused virtual machines, which are left by terminated creator processes, it is always recommended that CVM API callers should delete the virtual machines no longer being used.