# Syntax
```C
NOIR_STATUS NoirRescindVirtualProcessor(IN CVM_HANDLE VirtualMachine,IN ULONG32 VpIndex);
```
```vb
Declare Function NoirRescindVirtualProcessor Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects the handle of the virtual machine in which the target virtual processor is located.

`VpIndex`

This parameter expects the index value of the virtual processor to be rescinded execution.

## Return Value
The `NoirRescindVirtualProcessor` function either returns `NOIR_SUCCESS` or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | The vCPU is rescinded successfully. |
| NOIR_UNSUCCESSFUL | Either the library is not connected to the NoirVisor driver, or you specified a non-existent virtual machine handle. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_VCPU_NOT_EXIST | The vCPU does not exist. |
| NOIR_ALREADY_RESCINDED | The vCPU was already rescinded. |

## Remarks
Rescinding a virtual processor allows the User Hypervisor to abort the execution of the vCPU on another thread. The User Hypervisor may use this function to return the control-flow to the User Hypervisor when it needs to do something with the guest. (e.g: injecting an interrupt.)