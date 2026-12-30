# Map Parallax & Weather Studio — 2.5D Arenas

**Layered 2.5D arena builder with time-of-day lighting, rain, and calibrated wet floor reflections in Godot 4.6 (.NET 8 / C#)** for [Threadbound: Expedition Zero](https://github.com/xanoju/ProjetoLimb).

![Map Parallax Studio — Live 5-Layer Parallax Pan](docs/images/maps-01-parallax-demo.gif)

## Problem Solved

Different industrial arenas have different floor heights and perspectives, causing uncalibrated rain reflections, flooding over doorways, or floating characters. **Map Parallax & Weather Studio** exposes layer depth, atmospheric lighting, particles, and per-map flood height calibration in real time.

## Key Features

- **5-Layer Parallax Stack:** Sky, distant horizon, midground structures, playable arena floor, and foreground framing with editable `Depth X/Y` and ambient drift.
- **Time-of-Day & Weather Presets:** Dawn, Day, Sunset, Night, Eclipse, and Storm lighting combined with clear, rain, or flooded states.
- **Calibrated Wet Floor Shader:** Controls reflection intensity, rain ripples, dash water splashes, and exact flood horizon height per map.
- **Integrated Duel Arena Selector:** Lets players switch map, time-of-day, and rain/flooding live before starting a duel.

## Gallery

| Map 2.5D Studio · DoF & Fog | Weather & Wet Floor Controls |
| :---: | :---: |
| ![DoF and Parallax Editor](docs/images/maps-02-dof-parallax-editor.webp) | ![Weather and Wet Floor](docs/images/maps-01-editor-clima-piso.webp) |

| Live Arena & Weather Selector | Industrial Street · Sunset + Flooding | Skyline Viaduct · Night + Rain |
| :---: | :---: | :---: |
| ![Arena Selector](docs/images/maps-02-selecao-arenas.webp) | ![Industrial Street Flooding](docs/images/maps-03-rua-alagamento.webp) | ![Viaduct Night Rain](docs/images/maps-04-viaduto-chuva.webp) |

## Architecture Reference (Main Game Repository)

Inside the full Threadbound project, this showcase corresponds to:
- `Game/Scripts/MapParallaxStudio/` and `Game/Scripts/Lighting/` (preserving `Core/` completely untouched).

---

## Parte do Ecossistema Threadbound: Expedição Zero

> **PT-BR:** O **Map Parallax & Weather Studio** controla camadas 2.5D, iluminação por período, chuva, partículas atmosféricas e altura real do alagamento por mapa.

- **01 · [BoneRig Studio](https://github.com/xanoju/threadbound-bone-rig-studio)**
- **02 · [Character & Skill Studio](https://github.com/xanoju/threadbound-skill-character-studio)**
- **03 · [Map Parallax & Weather Studio](https://github.com/xanoju/threadbound-map-parallax-studio)** *(você está aqui)*
- **04 · [VFX & Shader Studio](https://github.com/xanoju/threadbound-vfx-shader-studio)**
- **05 · [Combat Director & HUD Kit](https://github.com/xanoju/threadbound-combat-director)**
- **Jogo Final · [Threadbound: Expedição Zero](https://github.com/xanoju/ProjetoLimb)**
- **Portfólio Completo · [xanoju.github.io](https://xanoju.github.io)**
