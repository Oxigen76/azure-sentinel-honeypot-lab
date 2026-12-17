# Laborator honeypot cu Azure Sentinel

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![ro](https://img.shields.io/badge/lang-ro-blue.svg)](README_RO.md)

O mașină virtuală cu Windows 10 expusă intenționat la internet, cu autentificările eșuate colectate în Azure Log Analytics și afișate pe o hartă în Microsoft Sentinel. Am rulat laboratorul pe 8 și 9 ianuarie 2024, ca să învăț cum ajung evenimentele de pe o mașină Windows într-un SIEM.

> **Sursa:** am urmat [laboratorul Sentinel al lui Josh Madakor](https://github.com/joshmadakor1/Sentinel-Lab). Scriptul PowerShell de export și interogarea KQL de bază sunt din acel tutorial. Instalarea, depanarea și capturile sunt ale mele.

*🇬🇧 Available in [English](README.md)*

![Harta lumii cu autentificările eșuate și numărul lor pe grupuri de surse](screenshots/13-map.png)

## Ce am găsit

- **339 de autentificări eșuate pe hartă**, în zece grupuri de surse. Cele mai mari patru (Iran 89, Arabia Saudită 88, Olanda 84, Mongolia 59) reprezintă 94% din total.
- **O sursă a încercat același cont cam la trei minute.** În cele 17 rânduri vizibile într-o interogare, o adresă localizată în Mongolia a încercat `AZUREUSER` la intervale de 179–198 de secunde. Pare o încercare automată.
- **În date erau și testele mele.** Am generat 27 de eșecuri cu numele de cont `Dude`. Ele nu apar pe hartă și a trebuit să înțeleg de ce.

Raționamentul și limitele lui sunt în [docs/findings.md](docs/findings.md) (în engleză).

## Cum funcționează

```mermaid
graph LR
    I[Internet] -->|autentificări eșuate| VM[VM Windows 10<br/>honeypot]
    VM -->|Eveniment 4625| PS[Script PowerShell<br/>din tutorial]
    GEO[API de geolocalizare IP] -->|locație| PS
    PS -->|failed_rdp.log| LA[Log Analytics<br/>log personalizat]
    LA -->|KQL| S[Microsoft Sentinel<br/>hartă în workbook]
```

| Componentă | Detalii |
|------------|---------|
| Honeypot | VM cu Windows 10 Pro, regiunea UK South |
| Regulă de rețea | O singură regulă de intrare, numită `Danger`, care permite orice trafic |
| Sursa logurilor | Logul Security din Windows, Event ID 4625 |
| Tabel personalizat | `Failed_RDP_with_Geo_CL`, citit din `C:\ProgramData\failed_rdp.log` |
| SIEM | Microsoft Sentinel, pe workspace-ul `law-HPlab` |

Instalarea, pas cu pas: [docs/build-steps.md](docs/build-steps.md) (în engleză).

## O problemă rezolvată

| Problema | Ce am verificat | Rezultat |
|----------|-----------------|----------|
| VM-ul nu răspundea la ping: 96 de pachete trimise, niciunul primit | Regula din Azure permitea deja tot traficul, așa că m-am uitat la Windows Defender Firewall, pe VM | După ce am schimbat setările firewall-ului, au revenit 24 din 24 de pachete |

O regulă deschisă în cloud nu ajunge dacă firewall-ul mașinii blochează în continuare traficul. Capturi: [înainte](screenshots/06-ping-blocked.png), [după](screenshots/07-ping-allowed.png).

## Interogări

| Fișier | Ce face |
|--------|---------|
| [01-failed-sign-ins-by-source.kql](queries/01-failed-sign-ins-by-source.kql) | Numără eșecurile pe adresă sursă și locație. Este interogarea din spatele hărții |
| [02-failed-sign-ins-by-coordinates.kql](queries/02-failed-sign-ins-by-coordinates.kql) | Variantă din notițele mele, care numără pe perechi de coordonate |

## Limitări

- **Laborator ghidat:** am urmat un tutorial și l-am rulat cam o zi. Nu este o instalare de producție.
- **Fără reguli de detecție:** am construit o hartă, nu alerte sau un proces de răspuns la incidente.
- **Localizarea după IP este aproximativă.** Arată unde este înregistrată sau rutată o adresă, nu cine se află în spatele ei.
- **Logurile brute nu sunt incluse,** pentru că conțin adrese IP.
- **Nesigur în mod intenționat:** VM-ul accepta tot traficul de intrare. Fă asta doar cu o mașină de unică folosință, fără nimic de valoare pe ea.

Resursele Azure au fost șterse între timp. Adresele IP și ID-urile Azure sunt mascate în capturi.

## Ce am exersat

- Crearea în Azure a unui VM, a unui network security group și a unui workspace Log Analytics
- Citirea evenimentului Windows 4625: tipul de logon, codurile de stare și numele contului
- Colectarea unui log personalizat și extragerea câmpurilor cu KQL
- Construirea unui workbook în Sentinel
- Separarea propriilor teste de activitatea din exterior

## Structura repo-ului

```text
azure-sentinel-honeypot-lab/
├── README.md, README_RO.md   Documentația în engleză și română
├── docs/
│   ├── build-steps.md        Cum a fost construit laboratorul
│   └── findings.md           Ce arată datele și ce nu arată
├── queries/                  Interogări KQL
└── screenshots/              13 capturi alese
```

## Contact

**Dragoș Victor** · [GitHub](https://github.com/Oxigen76) · [LinkedIn](https://www.linkedin.com/in/dragos-n-9430b1274)

Acesta este un proiect de învățare, rulat într-un laborator personal.
