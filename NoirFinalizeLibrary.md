# Syntax
```C
void NoirFinalizeLibrary();
```
```vb
Declare Sub NoirFinalizeLibrary Lib "NoirCvmApi.dll" ()
```

## Parameters
This function has no parameters.

## Return Value
This function has no return value.

# Remarks
Finalization of library closes the connection to the NoirVisor driver. If you finalized the library, you must initialize the library again in order to use NoirVisor Customizable VM functionality.