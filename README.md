# Azure Sentinel Honeypot Lab

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![ro](https://img.shields.io/badge/lang-ro-blue.svg)](README_RO.md)

A Windows 10 virtual machine exposed to the internet on purpose, with its failed sign-ins collected in Azure Log Analytics and shown on a Microsoft Sentinel map. I ran the lab on 8 and 9 January 2024 to learn how events travel from a Windows host to a SIEM.

> **Credit:** I followed [Josh Madakor's Sentinel lab](https://github.com/joshmadakor1/Sentinel-Lab). The PowerShell exporter and the base KQL query are from that tutorial. The deployment, troubleshooting and screenshots are mine.

*🇷🇴 Disponibil și în [Română](README_RO.md)*

![World map of failed sign-ins, with counts per source group](screenshots/13-map.png)

## What I found

- **339 failed sign-ins on the map**, in ten source groups. The four largest (Iran 89, Saudi Arabia 88, Netherlands 84, Mongolia 59) make up 94% of them.
- **One source tried the same account about every three minutes.** In the 17 rows visible in one query, an address located in Mongolia tried `AZUREUSER` at intervals of 179 to 198 seconds. That looks automated.
- **My own tests were in the data too.** I generated 27 failures with the account name `Dude`. They are not on the map, and I had to work out why.

The reasoning and its limits are in [docs/findings.md](docs/findings.md).

## How it works

```mermaid
graph LR
    I[Internet] -->|failed sign-ins| VM[Windows 10 VM<br/>honeypot]
    VM -->|Event 4625| PS[PowerShell exporter<br/>from the tutorial]
    GEO[IP geolocation API] -->|location| PS
    PS -->|failed_rdp.log| LA[Log Analytics<br/>custom log]
    LA -->|KQL| S[Microsoft Sentinel<br/>workbook map]
```

| Component | Details |
|-----------|---------|
| Honeypot | Windows 10 Pro VM, UK South region |
| Network rule | One inbound rule named `Danger`, allowing any traffic |
| Log source | Windows Security log, Event ID 4625 |
| Custom table | `Failed_RDP_with_Geo_CL`, read from `C:\ProgramData\failed_rdp.log` |
| SIEM | Microsoft Sentinel on the `law-HPlab` workspace |

The setup, step by step: [docs/build-steps.md](docs/build-steps.md).

## A problem I solved

| Problem | What I checked | Result |
|---------|----------------|--------|
| The VM did not answer ping: 96 packets sent, none received | The Azure rule already allowed all traffic, so I looked at Windows Defender Firewall on the VM itself | After I changed the firewall settings, 24 of 24 packets came back |

An open cloud rule is not enough when the host firewall still blocks the traffic. Screenshots: [before](screenshots/06-ping-blocked.png), [after](screenshots/07-ping-allowed.png).

## Queries

| File | What it does |
|------|--------------|
| [01-failed-sign-ins-by-source.kql](queries/01-failed-sign-ins-by-source.kql) | Counts failures per source address and location. This is the query behind the map |
| [02-failed-sign-ins-by-coordinates.kql](queries/02-failed-sign-ins-by-coordinates.kql) | Variant from my notes that counts per pair of coordinates |

## Limitations

- **A guided lab:** I followed a tutorial and ran it for about a day. It is not a production deployment.
- **No detection rules:** I built a map, not alerts or an incident process.
- **IP location is approximate.** It shows where an address is registered or routed, not who is behind it.
- **The raw logs are not included,** because they contain IP addresses.
- **Deliberately unsafe:** the VM accepted all inbound traffic. Do this only with a disposable machine that holds nothing of value.

The Azure resources have since been deleted. IP addresses and Azure IDs are masked in the screenshots.

## What I practised

- Deploying a VM, a network security group and a Log Analytics workspace in Azure
- Reading Windows Event 4625: logon type, status codes and account name
- Collecting a custom log and extracting fields from it with KQL
- Building a Sentinel workbook
- Separating my own test traffic from outside activity

## Repository structure

```text
azure-sentinel-honeypot-lab/
├── README.md, README_RO.md   Documentation in English and Romanian
├── docs/
│   ├── build-steps.md        How the lab was set up
│   └── findings.md           What the data shows, and what it does not
├── queries/                  KQL queries
└── screenshots/              13 selected screenshots
```

## Contact

**Dragoș Victor** · [GitHub](https://github.com/Oxigen76) · [LinkedIn](https://www.linkedin.com/in/dragos-n-9430b1274)

This is a learning project, run in a personal lab.
