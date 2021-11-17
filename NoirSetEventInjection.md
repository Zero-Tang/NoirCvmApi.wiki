# Syntax
```C
NOIR_STATUS NoirSetEventInjection(IN CVM_HANDLE VirtualMachine,IN ULONG32 VpIndex,IN BOOLEAN Valid,IN BYTE Vector,IN BYTE Type,IN BYTE Priority,IN BOOLEAN ErrorCodeValid,IN ULONG32 ErrorCode);
```
```vb
Declare Function NoirSetEventInjection Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByVal VpIndex As UInteger, ByVal Valid As Boolean, ByVal Vector As Byte, ByVal Type As Byte, ByVal Priority As Byte, ByVal ErrorCodeValid As Boolean, ByVal ErrorCode As UInteger) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects the handle of the virtual machine in which the target virtual processor is located.

`VpIndex`

This parameter expects the index value of the virtual processor.

`Valid`

This parameter specifies whether the event will be injected. If the previously injected event was not taken by the Guest vCPU, specifying `False` would cancel the event.

`Vector`

This parameter specifies the vector on IDT (Interrupt Descriptor Table on either Protected Mode or Long Mode) or IVT (Interrupt Vector Table on Real Mode) of the event. The valid range is 0 to 255.

`Type`

This parameter specifies the type of the event. The supported types of events are:

| Constant Name | Value | Description |
|---|---|---|
| `NoirEventTypeExternalInterrupt` | 0 | The event to be injected is an external interrupt. |
| `NoirEventTypeNonMaskableInterrupt` | 2 | The event to be injected is an NMI. |
| `NoirEventTypeFaultTrapException` | 3 | The event to be injected is an exception. |
| `NoirEventTypeSoftwareInterrupt` | 4 | The event to be injected is a software interrupt (caused by `int` instruction). |

Specifying an unknown value would cause the vCPU failed to run.

`Priority`

This parameter specifies the priority of the event. For events other than `NoirEventTypeExternalInterrupt`, this parameter is ignored. If the event type is `NoirEventTypeExternalInterrupt` and this parameter is zero, this event will never be taken by the Guest in that the lowest possible value of `CR8.TPR` is zero: only interrupts with priority larger than `CR8.TPR` will be taken by the guest.\
Valid values of this parameter is from 0 to 15.

`ErrorCodeValid`

This parameter specifies whether the event has an error code to be injected to the guest.

`ErrorCode`

This parameter specifies the error code of the event. If parameter `ErrorCodeValid` is specified as `False`, this parameter is ignored.

## Return Value
The `NoirSetEventInjection` function either returns `NOIR_SUCCESS` or an appropriate error status value.

| Return Value | Details |
|---|---|
| NOIR_SUCCESS | The event is injected successfully. |
| NOIR_UNSUCCESSFUL | Either the library is not connected to the NoirVisor driver, or you specified a non-existent virtual machine handle. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_VCPU_NOT_EXIST | The vCPU does not exist. |

## Remarks
If a previously injected event was not taken by the guest, invoking this function automatically cancels the previously injected event. \
The `Priority` parameter is only effective against the `CR8.TPR` for the guest. Event not taken by the guest will be overwritten regardless of the `Priority` of the event. This library does not maintain a queue for injected events, so user hypervisors should sort the events on their own. \
Injecting an exception with an invalid vector would cause the guest failed to run. For example, vector 2, specific to NMI, is an invalid vector for exceptions.