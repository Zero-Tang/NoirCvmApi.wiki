# Syntax
```C
typedef enum _NOIR_CVM_REGISTER_TYPE
{
	NoirCvmGeneralPurposeRegister,
	NoirCvmFlagsRegister,
	NoirCvmInstructionPointer,
	NoirCvmControlRegister,
	NoirCvmCr2Register,
	NoirCvmDebugRegister,
	NoirCvmDr67Register,
	NoirCvmSegmentRegister,
	NoirCvmFsGsRegister,
	NoirCvmDescriptorTable,
	NoirCvmTrLdtrRegister,
	NoirCvmSysCallMsrRegister,
	NoirCvmSysEnterMsrRegister,
	NoirCvmCr8Register,
	NoirCvmFxState,
	NoirCvmXsaveArea,
	NoirCvmXcr0Register,
	NoirCvmEferRegister,
	NoirCvmPatRegister,
	NoirCvmMaxmimumRegisterType
}NOIR_CVM_REGISTER_TYPE,*PNOIR_CVM_REGISTER_TYPE;
```
```vb
Enum NoirCvmRegisterType
    NoirCvmGeneralPurposeRegister
    NoirCvmFlagsRegister
    NoirCvmInstructionPointer
    NoirCvmControlRegister
    NoirCvmCr2Register
    NoirCvmDebugRegister
    NoirCvmDr67Register
    NoirCvmSegmentRegister
    NoirCvmFsGsRegister
    NoirCvmDescriptorTable
    NoirCvmTrLdtrRegister
    NoirCvmSysCallMsrRegister
    NoirCvmSysEnterMsrRegister
    NoirCvmCr8Register
    NoirCvmFxState
    NoirCvmXsaveArea
    NoirCvmXcr0Register
    NoirCvmEferRegister
    NoirCvmPatRegister
    NoirCvmMaximumRegisterType
End Enum
```

## Enumeration Constants
`NoirCvmGeneralPurposeRegister`

This constant expects sixteen 64-bit general-purpose registers (`rax`, `rcx`, `rdx`, `rbx`, `rsp`, `rbp`, `rsi`, `rdi`, and `r8`-`r15`).

`NoirCvmFlagsRegister`

This constant expects the 64-bit `rflags` register.

`NoirCvmInstructionPointer`

This constant expects the 64-bit `rip` register.

`NoirCvmControlRegister`

This constant expects three 64-bit control registers (`cr0`,  `cr3` and `cr4`). Please note that `cr2` and `cr8` are excluded from this set.

`NoirCvmCr2Register`

This constant expects the 64-bit `cr2` register.

`NoirCvmDebugRegister`

This constant expects four 64-bit debug registers (`dr0`, `dr1`, `dr2`, and `dr3`). Please note that `dr6` and `dr7` are excluded from this set.

`NoirCvmDr67Register`

This constant expects two 64-bit debug registers (`dr6` and `dr7`).

`NoirCvmSegmentRegister`

This constant expects four segment registers (`es`, `cs`, `ds` and `ss`), including their hidden states (attributes, limits and base addresses). Please note that `fs`, `gs`, `tr` and `ldtr` are excluded from this set.

`NoirCvmFsGsRegister`

This constant expects two segment registers (`fs` and `gs`), including their hidden states (attributes, limits and base addresses).

`NoirCvmDescriptorTable`

This constant expects two descriptor tables (`gdtr` and `idtr`), including both limits and base addresses.

`NoirCvmTrLdtrRegister`

This constant expects two segment registers (`tr` and `ldtr`), including their hidden states (attributes, limits and base addresses).

`NoirCvmSysCallMsrRegister`

This constant expects four model-specific registers (`star`, `lstar`, `cstar` and `sfmask`) used for `syscall` and `sysret` instructions. Please note that registers from [AMD Supervisor Entry Extensions](https://www.amd.com/system/files/TechDocs/57115.pdf) are excluded from this set.

`NoirCvmSysEnterMsrRegister`

This constant expects three model-specific registers (`sysenter_cs`, `sysenter_esp` and `sysenter_eip`) used for `sysenter` and `sysexit` instructions.

`NoirCvmCr8Register`

This constant expects the `cr8` register.

`NoirCvmFxState`

This constant expects the 512-byte State-Save Area for XMM, MMX and x87.

`NoirCvmXsaveArea`

This constant expects the `xsave` area for processor extended states.

`NoirCvmXcr0Register`

This constant expects the `xcr0` register.

`NoirCvmEferRegister`

This constant expects the `efer` register. This is MSR `0xC0000080` that stands for Extended Feature Enable Register.

`NoirCvmPatRegister`

This constant expects the `pat` register. This is MSR `0x277` that stands for Page Attributes Table.

`NoirCvmMaximumRegisterType`

This constant is reserved. Do not use.

# Remarks
The `NoirCvmRegisterType` enumeration lists available sets of registers for hypervisors of Customizable VMs.