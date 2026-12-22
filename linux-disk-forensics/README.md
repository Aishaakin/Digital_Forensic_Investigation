# Linux Disk Image Forensics

*A training challenge: examining a copy of a computer's hard drive to work out what its user had been doing.*

## What we investigated

A full copy (a "disk image") of a Linux laptop. We checked that the copy was intact using the fingerprint stored with it, then looked through its files, emails and command history.

## What we found

- The user had downloaded tools for attacking **Log4j**, a widely used software component with a serious, well-known weakness.
- A hidden command was designed to give another machine remote control of a Windows computer.
- The user installed **ZeroTier**, a tool that links computers over a private network.
- There was also everyday activity: gaming (Minecraft), email, videos and chat.

## Our conclusion

The evidence suggests the user was **preparing** to take remote control of a Windows computer.

## What we could not confirm

We found no proof that any attack succeeded, who the target was, or that ZeroTier was used to connect to it.

## Why it matters

Traces such as typed commands and downloads can reveal preparation for an attack. Keeping software updated closes known weaknesses like Log4j.

## What is in this folder

| File | What it is |
|---|---|
| [Linux_Disk_Forensics_Report.pdf](Linux_Disk_Forensics_Report.pdf) | The full technical report |
| [iocs.csv](iocs.csv) | Indicators of compromise (clues such as file fingerprints and web addresses), each with a verdict |
| [screenshots](screenshots/) | Evidence screenshots, numbered in report order |

**Verdicts in the CSV:** *malicious* (known harmful), *suspicious* (warning signs, not proven), *unverified* (seen, not confirmed either way), *benign* (harmless), *lab-only* (test or case-study network address or file), *reference* (identifies the evidence itself).

> **Safety:** do not visit any web address or IP address listed in the report or CSV.

## Credits

Portfolio report by **Aisha Akinsanya**, SOC Analyst.
This was a team project, completed with:

- Shukrah Muhammad
- Akinrinade Mariam Adejoke
- Miracle Chukwunazaekpere Chukwuma
- Oyindamola Kushimo
