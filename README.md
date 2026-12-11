# OSCP ARM64 Toolkit

A curated repository of offensive security scripts, binaries, and enumeration utilities organized for **ARM-based systems (such as Apple Silicon Kali VMs)** during OSCP lab and exam preparation.

## Contents Overview

| Category | Included Tools & Scripts |
| :--- | :--- |
| **Active Directory & Lateral Movement** | `BloodHound`, `BloodHound.py`, `SharpHound.ps1`, `CrackMapExec`, `DomainPasswordSpray`, `Invoke-TheHash`, `Rubeus-compiled`, `Azure-ADConnect.ps1`, `Import-ADUser.ps1` |
| **Windows Privilege Escalation** | `PEASS-ng`, `PrintSpoofer`, `Juicy-Potato`, `CVE-2021-1675`, `SeRestoreAbuse.exe`, `PrivescCheck`, `JAWS`, `PowerSploit`, `EventViewer-UACBypass`, `UAC-bypass`, `Windows-Exploit-Suggester` |
| **Credential & Host Triage** | `LaZagne`, `LaZagne.exe`, `PsLoggedon.exe`, `PsLoggedon64.exe`, `AES16_CBE_decrypt.py`, `FileCrawler` |
| **Shells, Scanning & Enumeration** | `ConPtyShell`, `C-Reverse-Shell`, `RustScan`, `Responder`, `Responder3`, `SNMP-Brute`, `RDPbruteforcer`, `Pentest-Service-Enumeration`, `Shodomain`, `SecLists` |
| **PowerShell Helpers** | `PowerShell-Watch`, `Watch-Command.ps1`, `Misc-PowerShell` |

## Usage Note

Verify hashes and permissions before running third-party binaries in your lab environment. Intended strictly for authorized lab practice and educational purposes.

## License

[MIT](LICENSE)
