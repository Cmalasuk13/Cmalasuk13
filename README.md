# Hi, I'm Christian

I work night-shift security, where I watch cameras and badge logs, and I'm studying cybersecurity at Gateway Technical
College. I'm working toward CompTIA A+ and aiming for an IT or data center role.

My day job is reading access logs and spotting what doesn't look right. These projects are me automating that same kind
of work, in the languages IT teams actually use.

## Projects

 Project | Language | What it does |
 [authwatch](https://github.com/Cmalasuk13/authwatch) | Python | Reads SSH and badge logs and flags brute force, password spraying, and impossible badge travel, mapped to MITRE ATT&CK 
 [hostcheck](https://github.com/Cmalasuk13/hostcheck) | Python | Checks ports, websites, TLS certificates, DNS and disks from one config file, in parallel, with Nagios-style exit codes 
 [linuxaudit](https://github.com/Cmalasuk13/linuxaudit) | Bash | Read-only audit of 14 Linux security settings, with a fix hint for each failure 
 [serversetup](https://github.com/Cmalasuk13/serversetup) | Bash | Idempotent baseline setup for a fresh Debian or Ubuntu server. Dry run by default, safe to run twice 
 [WinAudit](https://github.com/Cmalasuk13/WinAudit) | PowerShell | Read-only audit of 12 Windows security settings (firewall, Defender, SMBv1, BitLocker and more) 
 [persistcheck](https://github.com/Cmalasuk13/persistcheck) | PowerShell | Lists what starts automatically on Windows and flags suspicious persistence 
 [Powershell-Desktop-Backup-Cleanup](https://github.com/Cmalasuk13/Powershell-Desktop-Backup-Cleanup) | PowerShell | An earlier project: deletes old files, backs up the desktop, and renames files 

## How I build them

- **Tested.** Each project has automated tests and runs them on GitHub Actions.
- **Safe by default.** The audit tools only read. The setup tool shows a dry run before it changes anything.
- **Honest about gaps.** Checks that can't run report SKIP or UNKNOWN instead of guessing, and every README lists its limits.
- **Built with AI assistance.** I use Claude to write and review code, then run the tests, read the output and fix what
  breaks myself. For example, I tracked down a failing CI run on linuxaudit to a test that only worked as root.

## Skills in use

Python, Bash, PowerShell, Pester, GitHub Actions, Git, MITRE ATT&CK, log analysis, Linux and Windows hardening basics.

## Learning next

CompTIA A+, then Security+. Active Directory in a home lab. Writing detection rules.
