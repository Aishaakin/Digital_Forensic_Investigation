# Digital Forensics and Incident Response: Memory & Disk Forensics

## Overview
This collaborative GiSOC Team 2 report covers two complementary forensic exercises: Windows memory analysis and Windows disk-image analysis. It documents investigation paths, evidence interpretation and the answers to the case questions.

## Task 1 — Windows Memory Forensics
The team examined a memory image to investigate a suspicious PowerShell process. The report identified powershell.exe (PID 3692), running under the user Elon, with parent PID 4120. Its command line referenced a remote WebDAV resource and a rundll32 invocation of 3435.dll. Network and memory-string findings supported the observed references.

Threat intelligence associated the remote IP with StrelaStealer, but the report treats this as a likely family rather than a confirmed identification. The DLL was not recovered, and successful execution was not independently confirmed. The report recommends identifying the parent process and recovering the payload to strengthen attribution.

## Task 2 — Windows Disk Image Forensics (CorporateSecrets)
The team examined a Windows disk image to answer 35 questions about system configuration, user accounts, installed applications, browsing activity, file contents and execution history. The investigation used registry hives, browser databases, file signatures, the MFT, Prefetch and UserAssist records.

The report describes six user profiles and five browsers, including Tor Browser. It also examines renamed software, user-specific files and searches, and documents and messages concerning company information and employee activity. The findings illustrate why evidence must be correlated with the correct user, file and time.

**Limitations:** The screenshots show selected stages rather than every answer. File presence alone does not prove who created or used a file. The report identifies a data-protection lead that requires corroboration.

## Investigation approach
- Examine volatile process, command-line and network evidence in the memory image.
- Inspect the disk image with forensic tools and review system and user artefacts.
- Correlate independent artefacts and document uncertainty.
- Record findings and recommendations in the combined report.

## Source and credit
Source: *GiSOC_Team2_Combined_Forensics_Report Task 1& task 2* (GiSOC Digital Forensics and Incident Response). Collaborative work by GiSOC Team 2. See the original report for detailed evidence, screenshots and team credits.
