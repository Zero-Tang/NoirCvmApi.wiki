# Syntax
```C
BOOL NoirInitializeLibrary();
```
```vb
Declare Function NoirInitializeLibrary Lib "NoirCvmApi.dll" () As Boolean
```

## Parameters
This function has no parameters.

## Return Value
If the library was initialized successfully, the return value is `TRUE`. \
Most failures of initialization are because the NoirVisor driver is absent in the system.

# Remarks
Initialization of library includes behaviors like connecting to the NoirVisor driver. To use NoirVisor's Customizable VM functionality, you are required to initialize the library. \
If initialization fails, try to load NoirVisor driver.