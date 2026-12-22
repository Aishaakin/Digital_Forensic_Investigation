# Digital Forensic Investigation: SpottedInTheWild & SysInternals

## Overview
This collaborative GiSOC Team 2 report documents two separate Windows forensic investigations. It explains how evidence was preserved, examined and correlated to reconstruct suspicious activity. The cases are independent and should not be treated as one incident.

## Task 1 — SpottedInTheWild
The investigation examined a Windows disk image following unusual outbound traffic at FinTrust Bank. The team located a suspicious SANS SEC401.rar archive in the Administrator's Telegram Desktop downloads folder. The archive contained a PDF-like filename ending in .cmd, and VirusTotal associated the archive with WinRAR vulnerability CVE-2023-38831.

The team examined file-system metadata, extracted script strings and reviewed PowerShell event records. Findings included references to second-stage scripts, log-related activity, an attempted scheduled-task mechanism and a host-discovery results file. The report reconstructed a likely sequence from delivery to network discovery.

**Limitations:** The sandbox reported an access-denied response for the task-creation attempt; successful persistence on the original host was not confirmed. The report did not establish data exfiltration or identify the adversary.

## Task 2 — SysInternals Malware Investigation
This case examined a separate Windows 10 disk image after a user reported that a downloaded SysInternals toolset failed to launch and the computer slowed down. The team identified a suspicious SysInternals.exe in Public Downloads and correlated its hashes with external malware intelligence.

PowerShell history recorded changes to Defender, automatic updates and the hosts file. External sandbox results described a second-stage executable and an automatically starting service. The report assessed the file as a malicious downloader, with a Deyma family label reported by an antivirus engine.

**Limitations:** Sandbox behaviour is not the same as direct recovery from the disk image. The cause of the reported slowdown was not measured, and the exact order of untimestamped PowerShell commands could not be established.

## Investigation approach
- Preserve and verify the supplied evidence images.
- Examine file-system, registry and PowerShell artefacts.
- Correlate hashes and selected artefacts with external analysis.
- Document timelines, indicators, Diamond Models, MITRE ATT&CK mappings and limitations.

## Source and credit
Source: *Team 2 Digital Forensic Investigation Report Final* (GiSOC Digital Forensics and Incident Response). Collaborative work by GiSOC Team 2. See the original report for the complete evidence, screenshots and team credits.
