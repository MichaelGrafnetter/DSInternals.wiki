# DSInternals PowerShell Module

## Introduction
The DSInternals PowerShell Module exposes several internal and undocumented features of Active Directory. These include ntds.dit file manipulation, replication client, NT hash injection and hash calculation.

I have created it in my spare time and I am using it during my lectures to demonstrate how Active Directory works internally. The code has therefore many flaws and I could do better if I had more free time. ;-)

## Documentation
Getting started:
- [[Installing the DSInternals Module|Installation]]
- [[List of Cmdlets|Cmdlet-List]]
- [[Building the Module from Source Codes|Build-Process]]
- [[Contributing to the Project|Contributing]]

I have published a series of articles about the DSInternals module on [my blog](https://www.dsinternals.com/en/list-of-cmdlets-in-the-dsinternals-module/). Here are a few of them:

- [Auditing Active Directory Password Quality](https://www.dsinternals.com/en/auditing-active-directory-password-quality/)
- [Dumping ntds.dit files](https://www.dsinternals.com/en/dumping-ntds-dit-files-using-powershell/)
- [Retrieving Active Directory Passwords Remotely](https://www.dsinternals.com/en/retrieving-active-directory-passwords-remotely/)
- [Retrieving DPAPI Backup Keys from Active Directory](https://www.dsinternals.com/en/retrieving-dpapi-backup-keys-from-active-directory/)
- [Retrieving Cleartext GMSA Passwords from Active Directory](https://www.dsinternals.com/en/retrieving-cleartext-gmsa-passwords-from-active-directory/)
- [Peeking into the Active Directory Database](https://www.dsinternals.com/en/peeking-into-the-active-directory-database/)
- [Dumping and modifying Active Directory database using a bootable flash drive](https://www.dsinternals.com/en/dumping-modifying-active-directory-database-bootable-flash-drive/)

## Related Projects

- [Mimikatz](https://github.com/gentilkiwi/mimikatz) - The No.1 tool for pass-the-hash attacks. Can use the credentials extracted by the DSInternals module to do some nasty stuff.
- [NTDSXtract](https://github.com/csababarta/ntdsxtract) - A framework for ntds.dit parsing written in Python.
- [Get-bADpasswords](https://github.com/ZilentJack/Get-bADpasswords) - Uses the DSInternals module to audit the strength of AD passwords.
- [Esent Workbench](https://bitbucket.org/orthoprog/esentworkbench/wiki/Home) - Great tool for displaying the structure of ntds.dit files.