# CIPHER WARS — Live Binary Battle Dashboard

An interactive, single-file teaching dashboard covering **2,500 years of attacks**, from the Spartan scytale
to MOVEit. It's built for live security briefings and classroom sessions.

**Live demo:** https://saivignesh-1177.github.io/cipher-wars-dashboard/

## What it shows

| Panel | Purpose |
|---|---|
| **Attack Arsenal** | Historic and modern incidents (Enigma, Morris Worm, Stuxnet, Heartbleed, WannaCry, NotPetya, SolarWinds, Log4Shell, Colonial Pipeline, MOVEit …) |
| **Binary Battlefield** | Animated attacker-vs-defender view of the selected campaign |
| **Threat Dossier** | Year, actor class, vector, impact and the defensive lesson |
| **System Integrity / Live Telemetry / Event Stream** | A simulated SOC view of how the incident would look to defenders |
| **Anatomy of the Attack: Descent to the Atom Switch** | Follows one incident down the stack: application → OS → CPU → transistor → electrons |
| **History of Conflict** | Timeline from classical ciphers to modern cyber warfare |

Everything is **conceptual and simulated**. It contains no exploit code and makes no network calls. It is meant
for showing *why* defenses exist at each layer of the stack.

## Run it

Open `index.html` in any modern browser. It needs no build step and has no dependencies.

## Presenting tips

- Use full screen (F11) and pick an incident in the Arsenal. The other panels follow your selection.
- To tell the "defense in depth" story, walk the Descent panel from the top down.

## License

MIT
