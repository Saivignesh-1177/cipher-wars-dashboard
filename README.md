<p align="center">
  <img src="docs/header.png" width="100%" alt="cipher-wars-dashboard: 20 landmark attacks, scytale to MOVEit, traced down the stack to the bit they flipped. 20 attacks; 8 stack layers; 1 HTML file, offline">
</p>

**A single-file teaching dashboard that replays 20 landmark attacks, from the Spartan scytale (about 700 BC) to the MOVEit mass exploit (2023), and traces each one from the person who was tricked down through the application, OS, wire, CPU and memory to the bit the machine was fooled into trusting.** One HTML file, no dependencies, no network requests.

**Open it:** https://saivignesh-1177.github.io/cipher-wars-dashboard/

> Educational only. Every scenario describes the *concept*, the real-world attack vector and the
> defence that stopped it. There is no exploit code, payload or tooling in this repository.

## Why I built it

Most security training stops at "the attacker sent a phishing email" or "they exploited a CVE".
I wanted a tool that forces the question **"and then what physically happened?"**, because
defenders who understand the mechanism pick better controls than defenders who memorise headlines.

## Features

| Area | What it shows |
|---|---|
| **Attack arsenal** | 20 scenarios filterable by era: Ancient · Analog · Digital |
| **Kill-chain bar** | 7-stage progression (Recon → Actions on Objectives) lighting up live |
| **Descent panel** | The attack plays out across 8 layers, L0 Human → L7 Switch, with the real step at each layer |
| **Atom switch** | Live 8-bit register showing *which bits* the attack flips and why it matters |
| **Threat dossier** | Year, actor, vector, impact, and the defence/lesson |
| **Telemetry** | Packets fired, intrusions blocked, nodes breached, integrity gauge, threat level |
| **Event stream** | Colour-coded ATK / DEF / SYS log |
| **Timeline** | Click any point in history to load that era's attack |

### The 8-layer descent model

```
L0  Human        people & trust
L1  Application  software / message
L2  System       OS / apparatus
L3  Channel      network / wire
L4  Logic        CPU & instructions
L5  Memory       state & buffers
L6  Gates        binary decisions
L7  Switch       the atom (0/1)   <- where every attack bottoms out
```

## Scenarios

Scytale Intercept · Caesar Cipher Break · Enigma / ULTRA · Blue-Box Phreaking · Morris Worm ·
ILOVEYOU · Code Red · SQL Slammer · Operation Aurora · Stuxnet · Heartbleed · Sony Pictures Hack ·
Mirai Botnet · WannaCry · NotPetya · Equifax Breach · SolarWinds SUNBURST · Log4Shell ·
Colonial Pipeline · MOVEit Mass Exploit

## Run it

No build step, no dependencies, no network calls.

```bash
git clone https://github.com/Saivignesh-1177/cipher-wars-dashboard
cd cipher-wars-dashboard
# open index.html in any modern browser
```

## Skills demonstrated

Threat modeling across abstraction layers · Cyber Kill Chain · historical incident analysis
(Stuxnet, SolarWinds, Log4Shell, NotPetya) · defensive-control mapping · security
communication & training design · vanilla JS/CSS data visualisation.

## License

MIT. The embedded fonts (Barlow Condensed, IBM Plex Mono) are under the SIL Open Font License.
