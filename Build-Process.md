## Development Environment
If want to build the module from source codes yourself, you need to install these programs first:
- Microsoft Visual Studio 2013
- Windows Management Framework 5+
- (Optional) Git for Windows

## Build Steps
1. Install the prerequisities.
2. Checkout or download the source codes.
3. Run the "Scripts\Make.ps1" script from PowerShell.
4. The resulting module will appear in the "Build\bin\Release" folder.

## Debugging

1. Open the "Src\DSInternals.sln" file in Visual Studio.
2. Put any cmdlets you wish to debug into the "Src\DSInternals.PowerShell\Run-Cmdlets.ps1" script.
3. Set the _DSInternals.PowerShell_ project as StartUp Project.
4. Switch to the _Debug_ configuration.
5. Start debugging (F5).
