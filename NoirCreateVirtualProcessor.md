# Syntax
```C
NOIR_STATUS NoirCreateVirtualProcessor(IN CVM_HANDLE VirtualMachine,IN ULONG32 VpIndex);
```
```vb
Declare Function NoirCreateVirtualProcessor Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects the handle of virtual machine.

`VpIndex`

This parameter expects the index value of the virtual processor in the virtual machine. \
This parameter will be the APIC ID of this virtual processor.

## Return Value
The `NoirCreateVirtualProcessor` function either returns `NOIR_SUCCESS` or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | Creation of virtual processor is successful. |
| NOIR_UNSUCCESSFUL | The library is not connected to the NoirVisor Driver. Either you did not initialize the library, or the NoirVisor driver is not loaded. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_NOT_IMPLEMENTED | Your processor supports hardware-accelerated virtualization. However, the Customizable VM feature is not implemented for this processor. |
| NOIR_UNKNOWN_PROCESSOR | Your processor is manufactured by a rare vendor that NoirVisor does not know what kind of virtualization technology it provides. |
| NOIR_INSUFFICIENT_RESOURCES | System is out of resources. |
| NOIR_VCPU_ALREADY_CREATED | The virtual processor with specified `VpIndex` was already created. |

# Remarks
The `NoirCreateVirtualProcessor` function creates a virtual processor in a virtual machine. \
The term "virtual processor" are often abbreviated as "vCPU".