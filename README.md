# MultiScope ATC

A radar simulator made by two student air traffic controllers, built with **Godot 4** and **C#**.

You work arrivals and departures at **EHAM (Amsterdam Schiphol)** with your voice and a radar scope. Pick the sector you want to work and AI controllers run the rest. MultiScope Air Traffic Control is in Early Access on Steam for Windows, Linux (including SteamOS) and macOS.

- **[MultiScope Air Traffic Control on Steam](https://store.steampowered.com/app/4832540/MultiScope_Air_Traffic_Control/)**
- **[Join the Discord](https://discord.gg/BDvP6ZuY5m)**

> This repository is the public home for **release notes and announcements**. The game's source code is closed and lives in a private repository. See [LICENSE](LICENSE).

---

## Releases

- **[Latest release](https://github.com/Dalimk/MultiScope-ATC-Releases/releases/latest)**
- **[All releases](https://github.com/Dalimk/MultiScope-ATC-Releases/releases)**
- **[Full changelog](CHANGELOG.md)**
- **[Roadmap](ROADMAP.md)**: where the game is heading

Every new version is published here as a GitHub Release. To be notified, watch this repo with Watch, then Custom, then Releases.

---

## Features

### Voice and radio

- **Voice control with our own speech model.** Trained on ATC phraseology, it understands callsigns, flight levels, QNH, ILS clearances and waypoint names, copes with accents and responds in about a fifth of a second. It runs on your graphics card or your processor, entirely on your own PC, with no internet connection needed. Talk naturally, and say "correction" to fix a mistake.
- **ICAO and FAA phraseology**, including rates, crossing restrictions, holds, direct-to and hand-offs.
- **Pilots with accents.** 102 voices across 23 accent groups, matched to each airline's home country, on a frequency that sounds like real VHF. One aircraft talks at a time, and keying over someone gets you a blocked transmission.

### Control

- **Single sector or multisector.** Work Schiphol approach on its own, or play in the whole Amsterdam FIR and take over any approach sector, or hand it back, at any time.
- **AI controllers on the other positions.** Amsterdam ACC, Schiphol Tower and Rotterdam Approach are worked by AI controllers that coordinate with you and with each other. The AI approach controller sequences the arrivals, keeps every aircraft separated and shows you what it is working around.
- **Arrival and departure managers.** The AMAN plans runway slots, expected approach times and holding delays for the arrivals. The DMAN plans take-off slots for the departures.
- **COSYS coordination.** Coordinate with neighbouring sectors: early handovers, transfer levels, departure releases, go-around informs and airspace delegation.
- **Conflict detection.** Real-time STCA, wake turbulence separation (ICAO or RECAT) and airspace infringement warnings.
- **Multiplayer.** Host a session through Steam and work the sectors together with friends, each player on their own position.

### Simulation

- **Realistic aircraft performance.** 89 aircraft types, each with its own climb, descent, speed and turn figures, and an altitude-varying wind model.
- **Accurate altitudes.** Full QNH / pressure-altitude model; flight levels hold correctly as the altimeter setting changes.
- **ILS approaches, landings and go-arounds.** Aircraft flare, roll out and vacate the runway. Crosswind, tailwind and tight spacing trigger go-arounds and missed approaches.
- **Holding patterns** with all three ICAO entry types and wind-compensated timing.
- **SID/STAR route following** with fly-by turn anticipation and speed and altitude restrictions.
- **Schedule-driven traffic.** Real callsigns, types, registrations and routes, including a Real World mode that plays a real daily schedule, plus general aviation traffic with its own runway logic.

### Getting started and progress

- **The Academy.** 13 lessons and 12 COSYS scenarios teach approach work step by step in a fictional training airspace.
- **Phraseology trainer** that drills radio calls by voice and grades them with the same recogniser the game uses.
- **Four difficulty presets**, from Beginner to Expert, or fully custom.
- **Controller career** with ranks, medals, session grades and lifetime stats.
- **Aircraft collection.** Every aircraft type and airline you handle becomes a card, and rarer types are rarer cards.
- **Steam leaderboards**, with separate boards for sessions worked by voice only.
- **Steam achievements and Steam Cloud saves**, plus manual save slots and autosave.

### Accessibility and extras

- Colourblind display modes, pilot subtitles, audio mix sliders, rebindable controls and Discord Rich Presence.

---

## Status

In Steam Early Access, with EHAM (Amsterdam Schiphol) as the first airport. The [roadmap](ROADMAP.md) shows what we plan to work on next.

---

## License

MultiScope ATC is **all rights reserved**. The source code, assets, and
documentation are the property of Scope Studios and may not be
reproduced, distributed, or modified without prior written permission. See [LICENSE](LICENSE).
