# Current Development

## Qt Version

### At this time there is active development on the Qt variant of this software that will ensure cross platform compatibility. Currently the status of the Qt version is as follows:

### Progress
1. Significant progress has been made converting the WPF look and feel using the native Qt toolset. Custom button animation has slowed progress, however a great deal of knowledge has been gained during this process. There will be a section of this Wiki devoted to custom button graphics, as it seems there was little information available online. 
2. Backend Logic is fairly straightforward, especially given the ease of interacting with SQLite, which is the local database provider for this application. Some bug-checking will be required, but the logic portion should have the same flow in C++ as is found in the C# version. 
3. Work remains to complete the custom chrome logic, but that will require some extensive testing, as Qt does not support the DragMove() function/method that is available in WPF. This requires a custom mouse move event to be created, which throws in some complications. I anticipate that a section of this Wiki will be devoted to that custom event as well, since most information available online is sporadic. 

### Completed
1. The main window and all buttons and styling have been completed. 
2. Initial creation and connection to the internal database is complete. 
