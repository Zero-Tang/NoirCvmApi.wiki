# Syntax
```C
typedef struct _NOIR_ADDRESS_MAPPING
{
	ULONG64 GPA;
	ULONG64 HVA;
	ULONG32 NumberOfPages;
	union
	{
		struct
		{
			ULONG32 Present:1;
			ULONG32 Write:1;
			ULONG32 Execute:1;
			ULONG32 User:1;
			ULONG32 Caching:3;
			ULONG32 PageSize:2;
			ULONG32 Reserved:23;
		};
		ULONG32 Value;
	}Attributes;
}NOIR_ADDRESS_MAPPING,*PNOIR_ADDRESS_MAPPING;

#define NoirMemoryTypeUncacheable		0
#define NoirMemoryTypeWriteCombining		1
#define NoirMemoryTypeWriteThrough		4
#define NoirMemoryTypeWriteProtect		5
#define NoirMemoryTypeWriteBack			6

NOIR_STATUS NoirSetAddressMapping(IN CVM_HANDLE VmHandle,IN PNOIR_ADDRESS_MAPPING MappingInformation);
```
```vb
Structure NoirAddressMapping
    Dim GPA As ULong
    Dim HVA As ULong
    Dim NumberOfPages As UInteger
    Dim Attributes As Integer
End Structure

Const NoirPageSizeShift As Integer = 12

Const NoirAddressMapPresent As Integer = &H1
Const NoirAddressMapWrite As Integer = &H2
Const NoirAddressMapExecute As Integer = &H4
Const NoirAddressMapUser As Integer = &H8
Const NoirAddressMapCacheShift As Integer = 4
Const NoirAddressMapLargePage As Integer = &H80

Const NoirMemoryTypeUncacheable As Integer = 0
Const NoirMemoryTypeWriteCombining As Integer = 1
Const NoirMemoryTypeWriteThrough As Integer = 4
Const NoirMemoryTypeWriteProtect As Integer = 5
Const NoirMemoryTypeWriteBack As Integer = 6

Declare Function NoirSetAddressMapping Lib "NoirCvmApi.dll" (ByVal VirtualMachine As Long, ByRef AddressMapping As NoirAddressMapping) As Integer
```

## Parameters
`VirtualMachine`

This parameter expects a handle to the virtual machine you are going to set address mapping.

`AddressMapping`

This parameter specifies how the hypervisor will map the physical memory for this virtual machine.


## Address Mapping
`GPA`

GPA is the acronym that stands for `Guest Physical Address`.

`HVA`

HVA is the acronym that stands for `Host Virtual Address`. The specified memory must be allocated in granularity of pages and must be locked. \
Note: large pages allocated by `VirtualAlloc` function are automatically locked.

`NumberOfPages`

This member specifies how many pages will be mapped. The exact size of the mapping range depends on `PageSize` member in `Attributes`.

### Address Mapping Attributes
`Present`

This member specifies whether the page will be present in the physical memory of the virtual machine. Specifying `1` will map the pages. Otherwise, the pages will be unmapped.

`Write`

This member specifies whether the virtual machine has write access to the physical memory. Specifying `1` will grant write permission to the pages. Otherwise, write permission to the pages will be revoked.

`Execute`

This member specifies whether the virtual machine has execution access to the physical memory. Specifying `1` will grant execution permission to the pages. Otherwise, execution permission to the pages will be revoked.

`User`

This member specifies whether user-mode programs in this virtual machine has access to the physical memory. Specifying `1` will grant permission to access the pages for user-mode programs in the virtual machine. Otherwise, such permission will be revoked.

`Caching`

This member specifies how the caching mechanism is enabled per-pages. Please note that this member ignores how the `MTRR` registers work.
| Memory Type Constant | Details |
|---|---|
| NoirMemoryTypeUncacheable | The pages will be uncacheable. (UC) |
| NoirMemoryTypeWriteCombining | The pages will be uncached, and write-combined. (WC) |
| NoirMemoryTypeWriteThrough | The pages will be cached, but write-through only. (WT) |
| NoirMemoryTypeWriteProtect| The pages will be cached, but write-protect. (WP) |
| NoirMemoryTypeWriteBack | The pages will be cached, write-back. (WB) |

`PageSize`

This member species the size of the pages to be mapped.
- `0` indicates the pages have size of 4KiB.
- `1` indicates the pages have size of 2MiB.
- `2` indicates the pages have size of 1GiB.
- `3` indicates the pages have size of 512GiB.

Currently, only 4KiB-size page is implemented.

`Reserved`

This field is reserved.

# Return Value
The `NoirSetAddressMapping` function either returns `NOIR_SUCCESS` or an appropriate error status value.
| Return Value | Details |
|---|---|
| NOIR_SUCCESS | The pages are mapped successfully. |
| NOIR_UNSUCCESSFUL | The library is not connected to the NoirVisor Driver. Either you did not initialize the library, or the NoirVisor driver is not loaded. |
| NOIR_HYPERVISION_ABSENT | NoirVisor did not subvert the host system. Consult the NoirVisor loader. |
| NOIR_NOT_IMPLEMENTED | There are two possible reasons: <br> 1. Your processor supports hardware-accelerated virtualization. However, the Customizable VM feature is not implemented for this processor. <br> 2. You specified to map large pages, which are not currently supported. |
| NOIR_UNKNOWN_PROCESSOR | Your processor is manufactured by a rare vendor that NoirVisor does not know what kind of virtualization technology it provides. |
| NOIR_USER_PAGE_VIOLATION | The page violates the requirements of mapping in that you did not lock the pages. |

# Remarks
The `NoirSetAddressMapping` function either maps, unmaps the pages, or sets attributes of them. There are no specific functions that unmap pages. \
If you are using languages that do not support bit fields (e.g: Visual Basic), use logical operators (e.g: `and`, `or`, `not`, etc.) to set the `Attributes` member. \
**Caveat:** NoirVisor does not provide support to query the mapping relationships (e.g: corresponding `HVA` of the `GPA`). User hypervisors must implement their own data structures to save the mapping relationships. \
**Caveat:** Albeit NoirVisor checks if a page is locked while mapping, NoirVisor is not aware if a page is unlocked while its mapping is effective. If a page is unlocked before it is unmapped, guest reads can lead to host memory leaks and guest writes can cause host memory corruptions. User hypervisor's memory scheduler should unmap the page before unlocking it. \
*Note*: The `MTRR` registers (Memory-Type Range Register) are undefined in NoirVisor CVM. In other words, NoirVisor CVM does not emulate their behaviors. Guest accesses to these registers results in `#GP(0)` exceptions. User hypervisors should emulate their behaviors: intercept guest accesses to `MTRR`s and emulate their behavior by setting the `Caching` field of the address mapping. \
*Note*: The `A20` masking is not emulated by NoirVisor CVM. In other words, User hypervisors should emulate the behavior of A20 masking by changing the address mapping: map all guest's pages that share the 20th bit in address to the same host's pages.