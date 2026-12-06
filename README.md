# Mistria Co-op

Two-player co-op for **Fields of Mistria**: both players share one world (the host's world); the second player joins
with their own character, inventory and mine. Version **5.2.0-beta3.2** (beta).

The mod is based on the "Multiplayer" mod by **DeUlo** ([Nexus Mods, mod 802](https://www.nexusmods.com/fieldsofmistria/mods/802))
and is published here with the author's permission. This is an unofficial fan project, not affiliated with
NPC Studio. **No game files are included**; you need your own copy of the game on Steam.

## Features

- Shared farm world and time; you see the other player move around live.
- Shared story progress, quests, museum donations, relationships, chests, shipping and animals.
- Partner scenes and menus that wait for each other; a shared bed and housing.
- Optional marriage between the two players.
- Connection over a local network, a VPN (Tailscale/WireGuard) or Steam. No port forwarding needed.
- A small relay program (`relay/`, C#/.NET) carries the traffic between the two games.

What is tested and what is not: [`BESTANDSAUFNAHME.md`](BESTANDSAUFNAHME.md). Development log: [`MODLOG.md`](MODLOG.md).

## Requirements

- Fields of Mistria on Steam (each player has their own copy, same game build).
- [MOMI (Mods of Mistria Installer)](https://github.com/Garethp/Mods-of-Mistria-Installer/releases) v0.18.0 and MMAPI
  (installed together with the mods by MOMI).
- Windows or Linux (the relay exists for both; the native Linux build is the best tested).
- To build the relay yourself: .NET SDK 10 (`net10.0`).

## Install (short version)

1. Both players: start the game once, then close it. Back up your saves
   (Linux `~/.local/share/FieldsOfMistria/saves`, Windows `%LocalAppData%\FieldsOfMistria\saves`).
2. Install MOMI v0.18.0 and put the mod folder (`mod/`, renamed to `Multiplayer`) into MOMI's mods folder
   (Linux `~/mistria-mods/Multiplayer`, Windows `...\Fields of Mistria\mods\Multiplayer`). Run MOMI and click Install.
3. Build or download the relay (`relay/README.md`) and start it. Windows: `tools/windows/Setup.bat` does steps 2 and 3.
4. In game open the settings, tab "Multiplayer": one player chooses Host, the other Join and enters the host's address
   (for example `192.168.1.10`) and the shared join code.

Full step-by-step guide (German): [`ANLEITUNG.md`](ANLEITUNG.md), Windows quick guide (German): [`docs/LIES-MICH-WINDOWS.txt`](docs/LIES-MICH-WINDOWS.txt).
Relay details: [`relay/README.md`](relay/README.md).

## Layout

| Path | Content |
|------|---------|
| `mod/` | The MOMI mod (GML scripts, manifest, locale) |
| `relay/` | Relay program, unit, integration and stress tests |
| `tools/` | Build, package, deploy and lab scripts for development (Linux) |
| `docs/` | Plans and notes (mostly German) |

Most documentation is in German; the code and the relay README are in English.

## Credits

- **DeUlo**, author of the original Multiplayer mod.
- **Garethp** and contributors, MOMI (Mods of Mistria Installer), and the MMAPI authors.
- [LiteNetLib](https://github.com/RevenantX/LiteNetLib) and [BouncyCastle](https://www.bouncycastle.org/) used by the relay.
- NPC Studio for Fields of Mistria.

See [`NOTICE.md`](NOTICE.md) for the license situation (no license granted, all rights with the authors).
