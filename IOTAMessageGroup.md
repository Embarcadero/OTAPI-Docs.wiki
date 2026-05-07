```
...
  FMessageGroup: IOTAMessageGroup;
...

var
  MsgSvcs: IOTAMessageServices;
...
  if not Assigned(FMessageGroup) then
    Exit;
  MsgSvcs := BorlandIDEServices as IOTAMessageServices;
  MsgSvcs.AddTitleMessage(AMsg, FMessageGroup);
  MsgSvcs.ShowMessageView(FMessageGroup);
  MsgSvcs.NextMessage(True);
```