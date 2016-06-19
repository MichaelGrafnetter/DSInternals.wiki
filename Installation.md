## Getting the Module

### Option 1 - Online (PowerShell 5+)

Since PowerShell 5, you can install the DSInternals module directly from the official [PowerShell Gallery](https://www.powershellgallery.com/packages/DSInternals/) by running this command:

    Install-Module DSInternals

### Option 2 - Offline (Windows PowerShell 3+)

1. Download the [current release](https://github.com/MichaelGrafnetter/DSInternals/releases) from GitHub.
2. "Unblock" the ZIP file, using either the Properties dialog or the Unblock-File cmdlet. If you fail to do so, all the extracted DLLs will inherit this attribute and PowerShell will refuse to load them.
3. Extract the ZIP file to a temporary location.
4. Copy the DSInternals directory to your PowerShell modules directory, e.g. C:\Windows\system32\WindowsPowerShell\v1.0\Modules\DSInternals or C:\Users\John\Documents\WindowsPowerShell\Modules\DSInternals.
5. Launch Windows PowerShell.
6. (Optional) If you copied the module to a different directory than advised in step 4, you have to manually import it using the Import-Module .\DSInternals\DSInternals.psd1 command.
7. Start using the module and don't be evil.

## System Requirements

### Windows PowerShell
- Windows Management Framework 3+
- 64-bit or 32-bit PowerShell Host
- .NET Framework 4.5.1+

### Operating System
The cmdlets have been tested on these operating systems:
- Windows Server 2016 TP5
- Windows Server 2012 R2
- Windows Server 2008 R2
- Windows 10 64-bit
- Windows 8.1 64-bit
- Windows 7 64-bit
- Windows PE 5
- Windows PE 10

### Offline ntds.dit Access
The cmdlets have been successfully tested on databases retrieved from these systems:
- Windows Server 2003 R2
- Windows Server 2008 R2
- Windows Server 2012 R2
- Windows Server 2016 TP5

### Offline adamntds.dit Access
Account retrieval and manipulation is currently not supported on ADAM / AD LDS databases. DC info and schema retrieval should work.

### Database Replication
The replication cmdlets have been successfully tested against domain controllers running these systems:
- Windows Server 2003 R2
- Windows Server 2008 R2
- Windows Server 2012 R2
- Windows Server 2016 TP5