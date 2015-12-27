# DSInternals PowerShell Module

## Introduction
The DSInternals PowerShell Module exposes several internal and undocumented features of Active Directory. I have created it in my spare time and I am using it during my lectures to demonstrate how Active Directory works internally.

## Documentation
Getting started:
- [[Installing the DSInternals Module|Installation]]
- [[List of Cmdlets|Cmdlet-List]]
- [[Building the Module from Source Codes|Build-Process]]
- [[Contributing to the Project|Contributing]]

I have published a series of articles about the DSInternals module on [my blog](https://www.dsinternals.com/en/list-of-cmdlets-in-the-dsinternals-module/). Here are a few of them:

- [Dumping ntds.dit files](https://www.dsinternals.com/en/dumping-ntds-dit-files-using-powershell/)
- [Retrieving Active Directory Passwords Remotely](https://www.dsinternals.com/en/retrieving-active-directory-passwords-remotely/)
- [Detecting Weak Active Directory Passwords] (https://www.dsinternals.com/en/detecting-weak-active-directory-passwords/)
- [Retrieving DPAPI Backup Keys from Active Directory](https://www.dsinternals.com/en/retrieving-dpapi-backup-keys-from-active-directory/)
- [Peeking into the Active Directory Database](https://www.dsinternals.com/en/peeking-into-the-active-directory-database/)

## Related Projects

- [Mimikatz](https://github.com/gentilkiwi/mimikatz) - The No.1 tool for pass-the-hash attacks. Can be used in combination with the DSInternals module.
- [NTDSXtract](https://github.com/csababarta/ntdsxtract) - A framework for ntds.dit parsing written in Python.
- [Get-bADpasswords](https://github.com/ZilentJack/Get-bADpasswords) - Uses the DSInternals module.
- [Esent Workbench](https://bitbucket.org/gfkeogh/esentworkbench/wiki/Home) - Great tool for displaying the structure of ntds.dit files.
