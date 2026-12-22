# Digital Forensics & Incident Response Portfolio

A collection of digital forensic investigation reports, practical lab write-ups and learning projects completed through CyberDefenders, training programmes and publicly available forensic datasets.

## About this portfolio

This repository documents my development as a digital forensics and incident response (DFIR) practitioner. It focuses on how evidence is examined, how findings are supported and how an investigation is communicated through clear, structured reports.

## Portfolio focus areas

- Windows and Linux disk forensics
- Memory and endpoint forensics
- Network traffic and log analysis
- Browser, registry and user activity artefacts
- Malware-related incident investigations
- Timeline reconstruction and evidence correlation
- Indicators of compromise (IOCs) and incident reporting
- Mobile and cloud forensics (as projects are added)

## Suggested repository structure

```text
Digital-Forensics-Portfolio/
├── README.md
├── investigations/
│   └── case-name/
│       ├── README.md
│       ├── report.pdf
│       ├── screenshots/
│       └── iocs.csv
├── templates/
│   └── investigation-report-template.md
└── resources/
    └── dataset-sources.md
```

## Investigation report format

Each case may include:

1. Executive summary and case background
2. Scope, objectives and evidence sources
3. Evidence integrity and limitations
4. Tools and methodology
5. Findings and supporting screenshots
6. Timeline and evidence correlation
7. Indicators of compromise, where applicable
8. Conclusion and recommendations
9. References and credits

## Platforms and public datasets

| Source | Available material |
| --- | --- |
| [CyberDefenders](https://cyberdefenders.org/blue-team-labs/) | Blue-team forensic challenges and labs; access varies by challenge. |
| [Blue Team Labs Online](https://blueteamlabs.online/) | Browser investigations and downloadable challenges. |
| [Digital Corpora](https://digitalcorpora.org/) | Public disk images, memory dumps, packet captures and scenarios. |
| [NIST CFReDS](https://cfreds.nist.gov/) | Documented forensic reference datasets and test images. |
| [Ali Hadi DFIR Challenges](https://www.ashemery.com/dfir.html) | Downloadable forensic case images and investigation briefs. |
| [DFRWS Forensic Challenges](https://dfrws.org/forensic-challenges/) | Research-oriented forensic challenge datasets. |
| [CIRCL Training Materials](https://circl.lu/services/forensic-training-materials/) | Forensic training exercises and disk images. |
| [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/) | Network traffic analysis exercises and PCAP files. |
| [Netresec PCAP Collections](https://www.netresec.com/?page=PcapFiles) | Directory of publicly available network captures. |
| [Magnet Forensics CTF datasets](https://www.dfir.training/forensic-test-images/magnet-forensics-capture-the-flag-ctf-images) | Directory of past CTF evidence images across multiple platforms. |

## Tools and skills

Tools used across individual cases may include FTK Imager, Autopsy, Volatility, Wireshark, Registry Explorer, Event Viewer and timeline analysis utilities. Each report identifies the tools actually used in that investigation.

## Evidence and responsible publication

This portfolio is for educational purposes. Evidence is sourced from authorised training scenarios or publicly available datasets. Raw evidence, live malware, credentials and personal data are not included. Platform rules and dataset licences should be checked before publishing reports or screenshots. Challenge answers are shared only where permitted. Findings distinguish observed evidence from assumptions and unconfirmed hypotheses.

## Credits

Individual reports credit their original dataset providers, training platforms and any collaborators. Team investigations are identified as collaborative work; my contributions are described within each project where applicable.

## Disclaimer

All investigations are conducted in authorised learning environments. Reports reflect the evidence available in each case and are not claims of real-world incident attribution.
