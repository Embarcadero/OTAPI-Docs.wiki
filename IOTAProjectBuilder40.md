IOTAProjectBuilder40 methods and properties.

***

Up to Parent: [IUnknown](IInterface)

| Method | Description |
| ------------- | ------------- |
| GetShouldBuild| Returns True if the project is out of date and needs to be built. |
|BuildProject| Returns True if successfully built.  If Wait then the compile progress dialog waits for the user press OK.  If False, it does not wait if successful. |

| Property | Description |
| ------------- | ------------- |
| ShouldBuild| Calls GetShouldBuild.|
