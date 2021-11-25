# Syntax
```C
typedef enum _NOIR_CVM_VIRTUAL_PROCESSOR_OPTION_TYPE
{
	NoirCvmGuestVpOptions,
	NoirCvmExceptionBitmap,
	NoirCvmSchedulingPriority
}NOIR_CVM_VIRTUAL_PROCESSOR_OPTION_TYPE;*PNOIR_CVM_VIRTUAL_PROCESSOR_OPTION_TYPE;

typedef union _NOIR_CVM_VIRTUAL_PROCESSOR_OPTIONS
{
	struct
	{
		ULONG32 InterceptCpuid:1;
		ULONG32 InterceptMsr:1;
		ULONG32 InterceptInterruptWindow:1;
		ULONG32 InterceptExceptions:1;
		ULONG32 InterceptCr3:1;
		ULONG32 InterceptDrx:1;
		ULONG32 InterceptPause:1;
		ULONG32 Npiep:1;
		ULONG32 Reserved:24;
	};
	ULONG32 Value;
}NOIR_CVM_VIRTUAL_PROCESSOR_OPTIONS,*PNOIR_CVM_VIRTUAL_PROCESSOR_OPTIONS;
```

## Constants
`NoirCvmGuestVpOptions`

This option sets certain interception options.
| Bit Field | Description |
|---|---|
| `InterceptCpuid` | If this bit is set, execution of `cpuid` instruction in the Guest. |
| `InterceptMsr` | If this bit is set, execution of `rdmsr` and `wrmsr` instructions in the Guest. |
| `InterceptInterruptWindow` | If this bit is set, VM-Exit will occur when the vCPU enters a state ready to take external interrupts. |
| `InterceptExceptions` | If this bit is set, the `NoirCvmExceptionBitmap` option will be effective. When the vCPU encounters an exception and its corresponding bit is set, the exception will be intercepted. |
| `InterceptCr3` | If this bit is set, accesses to `CR3` register will be intercepted. |
| `InterceptDrx` | If this bit is set, accesses to debug registers will be intercepted. |
| `InterceptPause` | This is a reserved bit for `pause` instruction interception. Do not use. |
| `Npiep` | This is a reserved bit for "Non-Privileged Instruction Execution Prevention" functionality. Do not use. |
| `Reserved` | These are reserved bits for future design. Do not use. |

`NoirCvmExceptionBitmap`

This option sets the interceptions upon exceptions. Setting corresponding bit of an exception in the bitmap could trigger a VM-Exit when that exception is taken. For example, if bit 14 is set, then `#PF` (Page-Fault, Vector 14) Exception will be intercepted.

`NoirCvmSchedulingPriority`

This is a reserved option. Do not use.

## Remarks
Setting various bits in options can help User Hypervisors implement quasi-JTAG-level debuggers.