IOTAProject70 methods and properties.

***

Up to Parent: [IOTAProject40](IOTAProject40)

| Method | Description |
| ------------- | ------------- |
| AddFile | Call this function to add an arbitrary file to the project.  NOTE: some files have special meaning to different projects.  For example: adding VCL60.DCP will cause a new entry in a package project's "requires" list while it will be a raw file to any other project type.  Set IsUnitOrForm to true for files that are considered items that the project would process directly or indirectly (ie. .pas, .cpp, .rc, etc..) or can be opened in the code editor. For all others, including binary files (.res, .bpi, .dcp, etc..) set this to False. | 
| RemoveFile | Call this function to remove an arbitrary file from the project. This  must be a fully qualified filename. See GetModule in [IOTAProject40](IOTAProject40) above for info on obtaining this information from a Form name or unit name. |

There are no properties.
