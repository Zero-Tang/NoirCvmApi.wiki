# Syntax
```C
NOIR_STATUS NoirEditVirtualProcessorRegister(IN CVM_HANDLE VirtualMachine,IN ULONG32 VpIndex,IN NOIR_CVM_REGISTER_TYPE RegisterType,IN PVOID Buffer,IN ULONG32 BufferSize);
```
```vb
Declare Function NoirEditVirtualProcessorRegister Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal RegisterType As NoirCvmRegisterType, ByRef Buffer As Long, ByVal BufferSize As UInteger) As Integer
Declare Function NoirEditVirtualProcessorRegister Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal RegisterType As NoirCvmRegisterType, ByRef Buffer As NoirGeneralPurposeRegisterState, ByVal BufferSize As UInteger) As Integer
Declare Function NoirEditVirtualProcessorRegister Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal RegisterType As NoirCvmRegisterType, ByRef Buffer As NoirSegmentRegisterState, ByVal BufferSize As UInteger) As Integer
Declare Function NoirEditVirtualProcessorRegister Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal RegisterType As NoirCvmRegisterType, ByRef Buffer As NoirSegmentRegister, ByVal BufferSize As UInteger) As Integer
Declare Function NoirEditVirtualProcessorRegister Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal RegisterType As NoirCvmRegisterType, ByRef Buffer As NoirControlRegisterState, ByVal BufferSize As UInteger) As Integer
Declare Function NoirEditVirtualProcessorRegister Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal RegisterType As NoirCvmRegisterType, ByRef Buffer As NoirFxState, ByVal BufferSize As UInteger) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects the handle of the virtual machine in which the target virtual processor is located.

`VpIndex`

This parameter expects the index value of the virtual processor.

`RegisterType`

This parameter expects the identifier of a register group. See [`NoirCvmRegisterType` or `NOIR_CVM_REGISTER_TYPE` enumeration](https://github.com/Zero-Tang/NoirCvmApi/wiki/NoirCvmRegisterType).

`Buffer`

This parameter expects the buffer that includes the new contents of the specified set of registers.

`BufferSize`

This parameter expects the size of buffer.

## Return Value
The `NoirEditVirtualProcessorRegister` function either returns `NOIR_SUCCESS` or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | NoirVisor successfully read the register contents. |
| NOIR_UNSUCCESSFUL | Either the library is not connected to the NoirVisor driver, or you specified a non-existent virtual machine handle. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_VCPU_NOT_EXIST | The vCPU does not exist. |

# Remarks
The `NoirEditVirtualProcessorRegister` function writes a specified set of registers to a virtual processor in a virtual machine.