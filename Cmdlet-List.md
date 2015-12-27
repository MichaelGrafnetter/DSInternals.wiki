The DSInternals PowerShell Module currently contains these cmdlets:

Offline AD Database Access
--------------------------
- Get-ADDBAccount
- Get-ADDBDomainController
- Get-BootKey
- Get-ADDBBackupKey
- Get-ADDBSchemaAttribute
- Add-ADDBSidHistory
- Set-ADDBPrimaryGroup
- Set-ADDBDomainController
- Set-ADDBBootKey
- Remove-ADDBObject

Online AD Database Access
--------------------------
- Get-ADReplAccount
- Get-ADReplBackupKey
- Set-SamAccountPasswordHash

Password Hash Calculation
-------------------------
- ConvertTo-NTHash
- ConvertTo-LMHash
- ConvertTo-OrgIdHash

Password Decryption
-------------------
- ConvertFrom-ADManagedPasswordBlob
- ConvertFrom-UnicodePassword
- ConvertTo-UnicodePassword
- ConvertFrom-GPPrefPassword
- ConvertTo-GPPrefPassword

Miscellaneous
---------------
- ConvertTo-Hex
- Save-DPAPIBlob