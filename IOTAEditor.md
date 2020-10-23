IOTAEditor methods and properties.

***

Up to Parent: [IOTAEditor](IOTAEditor)

| Method | Description |
| ------------- | ------------- |
| AddNotifier |  Call this to register an IOTANotifier. The result is the index to be used when calling RemoveNotifier. If <0 then an error occurred.|
| GetFileName |  Returns the actual filename of this module editor. Rename through IOTAModule. |
| GetModified |  Returns the editor specific modified status.  |
| GetModule |  Returns the associated IOTAModule.  |
| MarkModified |  Mark this editor modified.  The associated module will also be modified.  |
| RemoveNotifier |  Call with the index obtained from AddNotifier.  |
| Show |  Show this editor.  If no views are active, at least one will be created. |
 
| Property | Description |
| ------------- | ------------- |
| FileName | Calls GetFileName.|
| Modified | Calls GetModified. |
| Module | Calls GetModule. |
