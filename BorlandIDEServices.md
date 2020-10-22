BorlandIDEServices is a variable to IBorlandIDEServices, and is the variable from which you obtain various interfaces to use.

For example,

```
var
  LDebuggerServices: [IOTADebuggerServices](IOTADebuggerServices);
```

```
if Supports(BorlandIDEServices, [IOTADebuggerServices](IOTADebuggerServices), LDebuggerServices) then
  begin
    // do something with LDebuggerServices here...
  end;
```
