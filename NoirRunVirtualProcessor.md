# Syntax
```C
typedef struct _NOIR_CVM_EXIT_CONTEXT
{
	NOIR_CVM_INTERCEPT_CODE InterceptCode;
	union
	{
		NOIR_CVM_CR_ACCESS_CONTEXT CrAccess;
		NOIR_CVM_DR_ACCESS_CONTEXT DrAccess;
		NOIR_CVM_EXCEPTION_CONTEXT Exception;
		NOIR_CVM_IO_CONTEXT Io;
		NOIR_CVM_MSR_CONTEXT Msr;
		NOIR_CVM_MEMORY_ACCESS_CONTEXT MemoryAccess;
		NOIR_CVM_CPUID_CONTEXT Cpuid;
	};
	SEGMENT_REGISTER Cs;
	ULONG64 Rip;
	ULONG64 Rflags;
	struct
	{
		ULONG32 Cpl:2;
		ULONG32 Pe:1;
		ULONG32 Lm:1;
		ULONG32 InterruptShadow:1;
		ULONG32 InstructionLength:4;
		ULONG32 Reserved:23;
	}VpState;
}NOIR_CVM_EXIT_CONTEXT,*PNOIR_CVM_EXIT_CONTEXT;

NOIR_STATUS NoirRunVirtualProcessor(IN CVM_HANDLE VmHandle,IN ULONG32 VpIndex,OUT PNOIR_CVM_EXIT_CONTEXT ExitContext);
```
```vb
<StructLayout(LayoutKind.Explicit)> Public Structure NoirCvmExitContext
        <FieldOffset(&H0)> Dim InterceptCode As NoirCvmInterceptCode
        <FieldOffset(&H8)> Dim Io As NoirCvmIoContext
        <FieldOffset(&H8)> Dim CrAccess As Integer
        <FieldOffset(&H8)> Dim DrAccess As Integer
        <FieldOffset(&H8)> Dim Cpuid As NoirCvmCpuidContext
        <FieldOffset(&H8)> Dim Msr As NoirCvmMsrContext
        <FieldOffset(&H8)> Dim MemoryAccess As NoirCvmMemoryAccessContext
        <FieldOffset(&H50)> Dim Cs As NoirSegmentRegister
        <FieldOffset(&H60)> Dim Rip As Long
        <FieldOffset(&H68)> Dim RFlags As Long
        <FieldOffset(&H70)> Dim VpState As Integer
End Structure

Declare Function NoirRunVirtualProcessor Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByRef ExitContext As NoirCvmExitContext) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects the handle of the virtual machine in which the target virtual processor is located.

`VpIndex`

This parameter expects the index value of the virtual processor to be run.

`ExitContext`

This parameter expects the buffer that receives the detail of VM-Exit.

## Return Value
The `NoirRunVirtualProcessor` function either returns `NOIR_SUCCESS` or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | NoirVisor successfully ran the vCPU and encountered a VM-Exit to be handled. |
| NOIR_UNSUCCESSFUL | The library is not connected to the NoirVisor Driver. Either you did not initialize the library, or the NoirVisor driver is not loaded. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_UNKNOWN_PROCESSOR | Your processor supports hardware-accelerated virtualization. However, the Customizable VM feature is not implemented for this processor. |

# Remarks
Although invalid state could cause a virtual processor fails to run, such failure is considered as a VM-Exit so the return value of this function would still be `NOIR_SUCCESS`.