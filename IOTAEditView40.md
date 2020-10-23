IOTAEditView40 methods and properties.

***

Up to Parent: [IInterface](IInterface)

| Method | Description |
| ------------- | ------------- |
| GetCursorPos |  Return the Current cursor position.  |
| SetCursorPos |  Set the current Cursor position.  |
| GetTopPos |  Return the Current top visible position.  |
| SetTopPos |  Set the current top visible position.  |
| GetViewSize |  Get size of the visible portion of the view in character cells.  |
| PosToCharPos |  Converts a linear buffer offset position to a CharPos.  |
| CharPosToPos |  Convert a CharPos to a linear buffer offset.  |
| ConvertPos |  Convert between a EdPos and a CharPos.  |
| GetAttributeAtPos |  Return the token attributes at the given EdPos. If IncludeMargin is true, the attribute at the right margin line is the margin line attribute, else it returns the actual char attribute. |
| SameView |  Returns true if this interface instance is connected to the same underlying view as the indicated instance. You must use this method in order to test for equality between views since several interface instances may share a single view.  You should also not hold onto these view interfaces for any length of time, unless a notifier is registered with the IOTASourceEditor so you can determine when the underlying implementation is vanishing.  | 

| Property | Description |
| ------------- | ------------- |
| CursorPos | Calls GetCursorPos or SetCursorPos. |
| TopPos | Calls GetTopPos or SetTopPos. |
| ViewSize | Calls ViewSize. |

