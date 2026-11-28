<!-- ===== README Design Studio theme header (swiss-design) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6d586d8924cd01f3c2534c54.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/8b6a7f0d7cf1dc841f7647d6.png" />
    <img alt="Mordhau Hero Banner" src="https://designreadme.top/assets/8b6a7f0d7cf1dc841f7647d6.png" width="100%" />
  </picture>
</p>

<div align="center">

# Mordhau Cheats

**Parry Timing · Stamina Tracker · Player ESP · Radar Overlay · Sound ESP**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5369caf3268051e2d43bc33b.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/7ef2d26e07a70476cf2e2a3f.png" />
      <img alt="Download Mordhau Cheats" src="https://designreadme.top/assets/7ef2d26e07a70476cf2e2a3f.png" width="198" height="54" />
    </picture>
  </a>
</p>

</div>

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Introduction

**Mordhau Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Parry Timing, Stamina Tracker, Player ESP, Radar Overlay and Sound ESP in a single process, with a module list that can be trimmed per session.

Mordhau is a medieval melee game with skill-based combat, customization and large battles. Players master feints, parries and chambering.

The overlay is designed around the actual decision points in Mordhau. Melee timing requires practice. Stamina management is critical. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Parry Timing can hide the rest; a player preparing for Frontline can load a profile that keeps Stamina Tracker, Player ESP and Radar Overlay on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module--hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Mordhau window.
4. Launch Mordhau and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Frontline or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 × 1080 | 2560 × 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\Mordhau\profiles`.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Parry Timing

**Summary:** Visual parry and counter window for incoming attacks.

Parry Timing shows a short visual window around the moment an incoming attack can be parried or countered. The window is derived from the attack animation and can be tuned per weapon class. It is a practice aid: the parry input remains manual.

| Parameter | What it changes |
|---|---|
| `window_size` | narrow, normal or wide; the visual tolerance |
| `weapon_profile` | a saved profile per weapon class |
| `show_counter` | on or off; adds a counter hint |

**Scenarios**
- Holding a duel on Grad against a fast weapon.
- Practising parry timing in a duel on Grad.

**Limits**
- The window is an approximation of the animation and may differ on high latency.

**Pairs with:** Stamina Tracker, Weapon Reach  
**Default hotkey:** `F1`

### 2. Stamina Tracker

**Summary:** Stamina, regeneration and exhaustion estimates.

Stamina Tracker shows the current stamina, regeneration rate and the point at which exhaustion would prevent another attack or dodge. The panel highlights the threshold and keeps a short history of recent drains. It is intended to support pacing in long duels and group fights.

| Parameter | What it changes |
|---|---|
| `alert_threshold` | 10 to 50 percent; the low-stamina warning |
| `show_history` | on or off; keeps a short stamina trace |
| `panel_position` | top, side or bottom; where the panel sits |

**Scenarios**
- Deciding whether to pressure or reset on Taiga.
- Checking stamina before a group fight on Taiga.

**Limits**
- Estimates are approximate and depend on armour weight and weapon class.

**Pairs with:** Parry Timing, Combo Trainer  
**Default hotkey:** `F2`

### 3. Player ESP

**Summary:** Player outlines with health, distance and class.

Player ESP draws players with colour-coded outlines, health bars and distance. The module can filter to enemies only and mark the last known direction after a player leaves vision. It is designed for melee fights where a single flank can decide the engagement.

| Parameter | What it changes |
|---|---|
| `max_distance` | 5 to 100 metres; the drawing range |
| `show_health` | on or off; adds a health bar |
| `class_filter` | all, infantry, archer or cavalry; the tracked classes |

**Scenarios**
- Finding a flanker on Camp.
- Checking the last position of an archer on Camp.

**Limits**
- Only shows players the client is already aware of; it does not reveal players outside the local session.

**Pairs with:** Radar Overlay, Sound ESP  
**Default hotkey:** `F3`

### 4. Radar Overlay

**Summary:** Expanded map with player positions and objectives.

The radar overlay replaces the stock minimap with a larger map that can be zoomed and panned. It draws player positions, objective markers and recent activity, and it keeps a short trail so you can read flanks. Manual markers can be placed to note chokepoints and spawn routes.

| Parameter | What it changes |
|---|---|
| `zoom` | 1.0 to 3.0; scales the radar view |
| `trail_length` | 0 to 10 seconds; how long position trails remain |
| `marker_limit` | 1 to 20; the number of manual markers per map |

**Scenarios**
- Reading a flank on Feitoria without opening the full map.
- Marking a chokepoint before a push on Feitoria.

**Limits**
- Radar data is limited to the local client's view; it does not stream positions from other players.

**Pairs with:** Player ESP, Sound ESP  
**Default hotkey:** `F4`

### 5. Sound ESP

**Summary:** Directional footstep and weapon cues drawn as screen rings.

Sound ESP converts the stereo audio mix into visual cues. Footsteps, weapon swings and impacts appear as expanding rings around the screen edge, with the ring's position matching the direction of the sound. The module is useful when audio is masked by voice chat or when you play at low volume.

| Parameter | What it changes |
|---|---|
| `radius` | 50 to 400 pixels; how far from the centre cues appear |
| `filter` | all or enemy; controls which sounds produce cues |
| `decay` | 0.5 to 3 seconds; how long each ring remains visible |

**Scenarios**
- Holding a corner on Contraband while a player approaches.
- Tracking a swing behind a wall on Contraband.

**Limits**
- Cues are only as precise as the game's stereo mix; surround virtualisation can blur direction.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `F5`

### 6. Weapon Reach

**Summary:** Reach and hitbox hints for the current weapon.

Weapon Reach shows the effective reach and hitbox of the current weapon, with a short comparison against the opponent's likely weapon class. The panel highlights the distance at which a trade becomes favourable. It is a reference aid, not an automatic attack.

| Parameter | What it changes |
|---|---|
| `show_reach` | on or off; draws the effective reach |
| `compare_class` | on or off; compares against the opponent's class |
| `opacity` | 10 to 100 percent; line transparency |

**Scenarios**
- Choosing the right distance in a duel on Castello.
- Checking reach before a group fight on Castello.

**Limits**
- Reach values are approximate and depend on the weapon skin and attack type.

**Pairs with:** Parry Timing, Stamina Tracker  
**Default hotkey:** `F6`

### 7. Combo Trainer

**Summary:** Combo routes and timing drills for practice.

Combo Trainer stores combo routes and shows the next input with a short timing bar. The panel can record a drill and compare the timing against a reference, and it keeps a short history of successful routes. It is intended for practice sessions, not for live automation.

| Parameter | What it changes |
|---|---|
| `combo_slots` | 1 to 10; the number of saved routes |
| `timing_bar` | on or off; shows the next input window |
| `record_mode` | on or off; records a practice drill |

**Scenarios**
- Practising a combo on Grad.
- Comparing two routes before a duel on Grad.

**Limits**
- Timing bars are based on the saved route and may not match every weapon speed.

**Pairs with:** Parry Timing, Stamina Tracker  
**Default hotkey:** `F7`

### 8. Config Panel

**Summary:** Profiles, hotkeys and per-class settings in one menu.

The config panel stores named profiles, lets you rebind hotkeys, adjust panel opacity and export or import settings as JSON. Profiles can be tied to a class or weapon so the overlay switches automatically when you change loadouts. This keeps the interface consistent across a session.

| Parameter | What it changes |
|---|---|
| `profile_slots` | 1 to 20; the number of saved profiles |
| `opacity` | 10 to 100 percent; overlay transparency |
| `panic_key` | any key; instantly hides every module |

**Scenarios**
- Switching from a duel profile to a group-fight profile on Taiga.
- Exporting a working config to a teammate before a match.

**Limits**
- Profiles are stored locally; they are not synced to a cloud account.

**Pairs with:** Parry Timing, Player ESP  
**Default hotkey:** `INSERT`

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Parry Timing | Combat | `F1` | Visual parry and counter window for incoming attacks. |
| Stamina Tracker | Combat | `F2` | Stamina, regeneration and exhaustion estimates. |
| Player ESP | World | `F3` | Player outlines with health, distance and class. |
| Radar Overlay | World | `F4` | Expanded map with player positions and objectives. |
| Sound ESP | World | `F5` | Directional footstep and weapon cues drawn as screen rings. |
| Weapon Reach | Reference | `F6` | Reach and hitbox hints for the current weapon. |
| Combo Trainer | Reference | `F7` | Combo routes and timing drills for practice. |
| Config Panel | System | `INSERT` | Profiles, hotkeys and per-class settings in one menu. |

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\Mordhau` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Mordhau modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Frontline** | large battles. Modules: Parry Timing, Stamina Tracker, Player ESP. |
| **Battle Royale** | survival. Modules: Parry Timing, Stamina Tracker, Player ESP, Radar Overlay. |
| **Horde** | co-op. Modules: Parry Timing, Stamina Tracker, Player ESP, Radar Overlay, Sound ESP. |
| **Duel** | 1v1. Modules: Parry Timing, Stamina Tracker, Player ESP. |

Map coverage includes Grad, Taiga, Camp, Feitoria, Contraband and Castello. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Mordhau is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Infantry** | Parry Timing, Stamina Tracker | Holds the line; unit and map data support the formation. |
| **Archer** | Stamina Tracker, Player ESP | Holds the angle; player and sound data support the shot. |
| **Cavalry** | Player ESP, Radar Overlay | Flanks the line; unit and map data support the charge. |
| **Engineer** | Radar Overlay, Sound ESP | Builds and repairs; resource and structure data support the base. |
| **Skirmisher** | Sound ESP, Weapon Reach | Finds the opening; player and sound data support the route. |

### Terminology used in this document

- **chamber** — a timed counter
- **feint** — a fake attack
- **morph** — an attack change
- **parry** — a timed block
- **stamina** — the combat resource
- **build** — a class loadout
- **objective** — a map goal
- **mercenary** — a custom class

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\Mordhau\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Mordhau Cheats?**

It is a Windows desktop overlay that adds optional information panels to Mordhau. The panel includes Parry Timing, Stamina Tracker, Player ESP, Radar Overlay and Sound ESP, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user's AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is `END` by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\Mordhau\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Changelog

- **v3.4 Stable** — refreshed module templates for Mordhau, added per-mode profiles and aligned the radar editor with the current map list.
- **v3.4 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with parry timing, stamina tracker and player esp.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## SEO Keywords

Mordhau Cheats, cheats for Mordhau, Mordhau scripts, Mordhau cheat panel, Mordhau ESP, Mordhau radar, Mordhau overlay, Mordhau Windows tool, Mordhau admin panel, Mordhau hotkey panel, Mordhau config, Mordhau tracker, Mordhau Frontline, Mordhau Grad, Mordhau 2026, Mordhau download, Mordhau aim assist, Mordhau recoil profiles

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Mordhau, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
