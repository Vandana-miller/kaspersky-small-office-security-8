<h1 align="center">Kaspersky Small Office Security 8 - Small Business Security Suite on Windows 10/11</h1>

<p align="center"><i>Kaspersky Small Office Security 8 is a security suite built by Kaspersky for small offices that need more than a consumer antivirus but not a full corporate platform. It bundles file and web protection, a password manager, encrypted backup, and patch management into a single installer. It is typically used by offices of a few dozen people or fewer that have no dedicated IT staff.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2b8a3e?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Kaspersky Small Office Security 8 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://vandana-miller.github.io/kaspersky-small-office-security-8/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Kaspersky Small Office Security 8

Kaspersky Small Office Security 8 is a small business security suite from Kaspersky Lab that combines antivirus, web filtering, a password manager, encrypted backup, and patch management in one product. Unlike consumer antivirus packages, it is licensed for multiple workstations and includes a web-based management console so one person can administer protection across the office. Unlike enterprise endpoint platforms, it does not require a server, a domain, or a dedicated administrator to deploy.

It was designed for offices that run Windows 10 and 11 machines in a mixed environment, often with shared files, shared browsers, and a handful of people who handle finance or client data. On a typical workstation it sits alongside productivity software and line-of-business applications, watching file activity and web traffic without requiring per-app configuration. The management console lives in the cloud, so the person who installed it can check on every machine from a browser rather than walking desk to desk.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core or faster |
| RAM | 2 GB | 4 GB or more |
| Network | Internet connection for activation and updates | Broadband connection |
| Storage | 1.5 GB free disk space | 4 GB free disk space |
| Licensing | One license covers a fixed number of workstations | License sized to the number of office PCs |

## What It Does

* Scans files, downloads, and running processes in real time and quarantines anything it flags as malicious.
* Blocks phishing pages and known malicious sites in supported browsers before they load.
* Stores office logins in an encrypted vault and fills them into websites and applications on request.
* Copies selected folders to an encrypted backup location on a schedule so files survive disk failure or ransomware.
* Detects missing Windows and application security updates and installs them from the management console.
* Reports the protection status of every licensed workstation through a web-based dashboard.
* Lets an administrator run a full scan or update definitions on one machine or the whole office at once.

## Why It's Useful

A small office often has one person who ends up handling IT alongside their real job. With separate antivirus, a password spreadsheet, a backup script, and manual Windows updates, that person is juggling four tools with four interfaces and no single view of whether anything is actually protected. Kaspersky Small Office Security 8 puts all four jobs behind one console, so a quick login shows which machines are up to date and which are not.

Ransomware is the specific risk this product is shaped around. The encrypted backup takes copies of chosen folders on a schedule, and because the copies are encrypted and stored separately from the originals, an infection on the workstation does not reach them. That means recovering from an attack is a matter of restoring files rather than paying or rebuilding.

Password reuse is another quiet problem in small teams, where people share logins for supplier portals or accounting tools because nobody set up a manager. The built-in vault gives everyone a place to keep credentials that is encrypted and tied to their own account, without the office having to buy and administer a separate password product.

## Getting Started

1. Download the installer from the Kaspersky website and run it on the first office workstation, accepting the default installation path.
2. When the setup wizard opens, sign in with a Kaspersky account or create one, since this account becomes the management console login.
3. Enter the activation code from your license email when prompted, then choose the number of devices you are licensing for this office.
4. Open the Protection section and confirm that File Anti-Virus and Web Anti-Virus are both switched on, then run a full scan on this machine to set a baseline.
5. From the console, send an activation link to the other office workstations so each one installs and registers without a manual code.
6. Open the Backup section, add the folders that hold business documents, and set a schedule so the first encrypted copy runs overnight.

## Common Tasks

**Add a new employee's PC to the console.** Install the suite on the new machine, sign in with the same Kaspersky account used for the office, and the workstation appears in the console device list within a few minutes. Assign it to the office license and confirm a full scan has completed.

**Restore a file from encrypted backup.** Open the Backup section, choose the device the file came from, and browse to the folder and date. Select the file, click Restore, and pick a destination folder on the local disk.

**Push missing Windows updates to the office.** Open the Patch Management view in the console, review the list of missing updates across devices, and select the machines to patch. Approve the updates and the workstations install them on their next check-in.

**Reset a forgotten vault password for an employee.** Open the Password Manager section in the console, select the user, and issue a vault reset from their profile. The employee sets a new master password on next sign-in, and existing entries remain available.

## FAQ

### Can I manage the office from a browser without installing a server?
Yes. The management console is hosted by Kaspersky, so you log in from any browser with your Kaspersky account. No on-premises server or domain controller is needed.

### What happens to encrypted backups if a workstation is infected with ransomware?
The backups are stored encrypted and separately from the workstation, so the infection cannot encrypt them. You restore affected files from the console or the local Backup section.

### Does the password manager work across the office or per person?
Each user gets their own encrypted vault tied to their account. The administrator can reset a vault but cannot read its contents, which keeps individual credentials private.

### How many workstations can one license cover?
The license is sold in device counts, typically in small blocks for offices. You choose the count at purchase and can add devices later from the console without reinstalling.

## Notes

Kaspersky Small Office Security is a trademark of Kaspersky Lab. This page describes the Windows 10/11 edition of version 8. Feature availability and licensing terms are set by Kaspersky and may change between releases.