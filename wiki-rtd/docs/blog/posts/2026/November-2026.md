--- 

date: 2026-11-29

--- 

# November 2026: Touch of Winter Audit

The RetroDECK Team have been hard at work stirring the development cauldron.

---

## Highlights

**News**

- The Bryant Review - RetroDECK 0.11.0 Teaser Article 
- RetroDECK 0.11.0 - Save Migration
- RetroDECK 0.11.0 - New RetroArch Systems
- RetroDECK 0.11.0 - ES-DE Changes

<!-- more -->

---

## RetroDECK 0.11.0 - Save Migration

<img src="../../../icon-rd.svg" width="75" alt=""> 

---

## The Bryant Review - Teaser Article 

<img src="../../../bryant-logo.webp" width="75" alt=""> 

Dash from The Bryant Review had a good interview session with the team to talk about our passion for video game preservation and other oddities.

[RetroDECK 0.11.0 Is Building Something Bigger Than Emulation](https://gardinerbryant.com/retrodeck-0-11-0-is-building-something-bigger-than-emulation/)

---
 
## RetroDECK 0.11.0 - Save Migration

**Why This Change Is Necessary?**

We don't take this change lightly but in the end it's all about protecting your saves and save states in the long term.

That cause is that RetroArch has introduced several new experimental cores for many systems, including higher-generation emulators that we tought was not possible before, such as Cemu, Vita3K, RPCS3, Xenia Edge and more. This expansion of new cores has been accelerated by rapid AI-assisted development.

The previous RetroDECK directory structure was based on the RetroArch structure as default AKA *everything was just jammed in there*. As RetroArch expands its core support to include more emulators and maybe even game engines / other things, directory conflicts become more likely. This will cause issues with the new systems where RetroArch cores and standalone emulators could share save paths, potentially causing incompatible saves or overwriting existing data.  

To mitigate this we conducted a comprehensive audit of save files that we talked about last month across all directory structures across all components, including all RetroArch cores.

The conclusion of the audit was we needed to reduce potential compatibility conflicts between RetroArch cores and standalone emulators and make each component manage its own save and state structure independently under `saves/` and `states/`. We also identified areas where directory mappings became inconsistent over time (our fault) and we will remove all such errors.

### Save Pathing Changes

Each component manages its own dedicated directory under `saves/` and `states/`. We are adding a to `-SA` suffix (short for **Standalone**) to all standalone components that distinguishes them from RetroArch cores that use the same system name. For example, `saves/Cemu-SA/` is reserved for the standalone Cemu emulator, while `saves/RetroArch/wiiu/Cemu/` refers to the RetroArch new Cemu core. 

RetroArch data and directory structure remains grouped under `saves/RetroArch/` and `states/RetroArch/`, keeping it separate from standalone component data.

The standalone components should also be aligned more closely to their real save structures. As they are today exposed into unknown RetroArch based save directories, with no way for users to know what the source directory is or how it reflects on each components standard documentation outside of the RetroDECK Wiki. 

### Example the new directory structure

```
saves/ or /states
├── RetroArch/
│   ├── gb/
│   ├── n64/
│   ├── psx/
│   ├── c64/
│   ├── snes/
│   └── ... <--- Ever Expanding RetroArch
├── Cemu-SA/
├── RPCS3-SA/
├── UZDoom-SA/
└── ... <--- Ever Expanding RetroDECK
```

---

## RetroDECK 0.11.0 - New RetroArch Systems

As we conducted the audit of all existing RetroArch cores and components we took the opportunity and added numerous additional cores, even experimental versions for you to enjoy in 0.11.0.

---

### Bandai Tamagotchi P1 (TamaLIBretro)

<img src="../../../tamagotchi.png" width="200" alt="Tamagotchi">

Bandai Tamagotchi P1 たまごっち "Egg Watch" a virtual pet companion released in 1996 emulated via the TamaLIBretro core.

**Path:** `roms/tamagotchi`

---

### Bandai Playdia (TamaLIBretro)

<img src="../../../playdia.png" width="200" alt="Playdia">

Bandai Playdia a Japanese console from 1994 and emulated via the PlaydiaEmu core.

**Path:** `roms/playdia`

---

### BBK A-series Electronic Dictionary (BBKEmu & GAM4980)

<img src="../../../bbk.png" width="200" alt="BBK Electronic Dictionary">

BBK A-series Electronic Dictionary a hugely popular handheld device in Chinese schools during the early 2000s. Emulated via BBKEmu & GAM4980 cores.

**Path:** `roms/bbk`

**Default**

BBKEmu

---

### CHIP-8 (JAXE)

<img src="../../../chip-8.png" width="200" alt="CHIP-8 ">

CHIP-8 is an interpreted programming language initially used on 8-bit microcomputers made in the mid-1970s and early video games emulated via the JAXE core.

**Path:** `roms/chip-8`

---

### Elektronika BK (bk)

<img src="../../../elektronika.png" width="200" alt="Elektronika BK">

Elektronika BK series of home computers made in the Soviet Union and released in 1985 emulated via the bk core.

**Path:** `roms/elektronika`

---

### Enterprise 64/128 (ep128emu)

<img src="../../../enterprise.png" width="200" alt="Enterprise">

The Enterprise 64 and 128 are British 8-bit home computers released in 1985 emulated via the ep128emu core.

**Path:** `roms/enterprise`

---

### Galaksija (galaksija)

<img src="../../../galaksija.png" width="200" alt="Galaksija">

Galaksija a Yugoslavian build-it-yourself DIY computer published in "Računari u vašoj kući" (Computers in your home) magazine back in 1983 and emulated via the galaksija core.

**Path:** `roms/galaksija`

---

### Native32 - Sunplus DVD / TV (Native32Emu)

<img src="../../../native32.png" width="200" alt="Native32">

Native32 is a game format developed by Sunplus for their DVD players and TV chipsets between 2005-2011 that had some built-in games, emulated via Native32Emu core.

**Path:** `roms/native32`

---

### Nicai (NicaiEmu)

<img src="../../../nicai.png" width="200" alt="Nicai">

Nicai is a game format developed by MStar phones between 2005-2011 made with Cool Bar Engine, emulated via NicaiEmu core.

**Path:** `roms/nicai`

---

###  Nintendo - Color TV-Game (Color TV-Game Simulator)

<img src="../../../colortvgame.png" width="200" alt="Color TV-Game">

The Color TV-Game is the first video game system ever made by Nintendo. The system was released as a series of five dedicated home video game consoles between 1977 and 1980.

**Path:** `roms/colortvgame`


---

### NUON - VM Labs (Nuance)

<img src="../../../nuon.png" width="200" alt="NUON">

NUON was a media-processing architecture embedded in a handful of DVD players made by VM Labs between 2000-2004, emulated via Nuance core.

**Path:** `roms/nuon`

---

### Oberon RISC Machine

<img src="../../../oberon.png" width="200" alt="Oberon">

Oberon is a general-purpose programming language first published in 1987 and made into the Oberon System during 1990, emulated via the Oberon core.

**Path:** `roms/oberon`

---

### Philips - P2000T (M2000)

<img src="../../../p2000t.png" width="200" alt="P2000T">

The Philips P2000T is an home computer from 1980 emulated via the M2000 core.

**Path:** `roms/p2000t`

---

### RetroArch Internet Radio

<img src="../../../radio.png" width="200" alt="P2000T">

Internet Radio via RetroArch.

**Path:** `roms/radio`

*A bit weird but... the core is already there... so lets add and make art for it Huzzah!*

---

### SEGA Dreamcast VMU (VeMUlator)

<img src="../../../dreamcastvmu.png" width="200" alt="VMU">

The SEGA Dreamcast VMU memory cards LCD screen, emulated via the VeMUlator core.

**Path:** `roms/dreamcastvmu`

---

### SEGA Model 3 (SuperModel)

<img src="../../../model3.png" width="200" alt="SuperModel">

Sega Model 3 arcade board emulated via the SuperModel core.

**Path:** `roms/model3`

---

### Sony PocketStation (pokketstation)

<img src="../../../pocketstation.png" width="200" alt="PocketStationg">

Sony PocketStation is a memory card peripheral with an LCD screen for the original PlayStation, emulated via pokketstation core.

**Path:** `roms/pocketstation`

---

### SPMP8000 (SPMP8000Emu)

<img src="../../../spmp8000.png" width="200" alt="SPMP8000">

SPMP8000 chipset based devices by Sunplus (PSPKOX, JXD1000 etc.) emulated via SPMP8000Emu core.

**Path:** `roms/spmp8000`

---

### Texas Instruments TI-83 (Numero)

<img src="../../../ti83.png" width="200" alt="TI-83">

The TI-83 series is a line of graphing calculators developed by Texas Instruments between 1996-2004, emulated via the Numero core.

**Path:** `roms/ti83`

---

### VaporSpec

<img src="../../../vaporspec.png" width="200" alt="VaporSpec">

VaporSpec is a fantasy console platform with capabilities similar to 80s game console, emulated via the VaporSpec core.

**Path:** `roms/vaporspec`

---

### New Experimental RetroArch Cores

Many new **experimental cores** are now available for selection in ES-DE for users that want to try them. 

A small amount of key highlights follow below:

- Apple II (AppleWin)
- Apple Macintosh (minivmac)
- Emerson Arcadia 2001 (AmiArcadia)
- Epoch Super Cassette Vision (EmuSCV & PD777)
- Playstation 2 (PCEE2) 
- Playstation 3 (RPCS3)
- SEGA Saturn (Emir - Ymir Core)
- WiiU (Cemu) 
- XBOX (Xemu)
- XBOX 360 (Xenia-Edge) 


---

## RetroDECK 0.11.0 - ES-DE Changes

### Our Own ES-DE Logic

Each component now defines its own ES-DE capabilities and configuration, replacing ES-DE's static XML lists: `es_find_rules.xml` and `es_systems.xml` and manual upkeep in their json files, freeing the project from the graps of ES-DEs structures. 

Thanks to that we have done several cool changes.

### Our Own ES-DE Naming Scheme

<img src="../../../es-de-lables.png" width="600" alt="ES-DE Lables">

We have implemented our own naming scheme in ES-DE for all emulator choices. Keep in mind that in ES-DE every system is referred to as an "emulator" whether or not it actually is one, while we use the term "component".

All entries have been updated to clearly distinguish between **Libretro Cores** and **Standalone** versions using the new `(Libretro Core)` in addition to the old `(Standalone)` tag. 
 
We also introduced more metadata tags to convey more information to users, such as: `[Performance]`, `[Accuracy]`, `[Specialized]`, `[Legacy]` and `[Default]` where applicable. This will allow the users to more closely understand what type of core it is.


### Cleanup and Reordering of Listings

Entries tagged the new `[Legacy]` tag are now placed at the bottom of the lists.

Directories dedicated to a specific emulator no longer display entries for other emulators. For example, `roms/mame` now only shows MAME variants, `roms/fbneo` only shows FinalBurn Neo variants and multi-grouped directories like `roms/arcade` shows all variants.

We also removed several entries that had been listed incorrectly.

---

## That is all for now

There are more features and improvements in the works, which will be shared in future blog updates!

As always, if you want to help with development, join the *💙-i-want-to-help* channel on **Discord** or reach out to us on other socials.

A big thank you to everyone for your continued support 🦈.

And for those that celebrate it we wish you a Happy Halloween!

// The RetroDECK Team

---

### RetroDECK: Community Links

| Category | Link | Description |
|----------|------|-------------|
| 🌐 Website | [retrodeck.net](https://retrodeck.net/) | Official RetroDECK homepage |
| 💬 Discord | [Join Discord](https://discord.gg/WDc5C9YWMx) | Discord community chat |
| 💬 Matrix | [Matrix Room](https://matrix.to/#/#retrodeck:matrix.org) | Open Matrix community space |
| 💬 Lemmy | [Lemmy Community](https://lemmy.zip/c/retrodeck) | RetroDECK community on Lemmy |
| 💬 Reddit | [r/retrodeck](https://reddit.com/r/retrodeck) | RetroDECK subreddit |
| 📖 Wiki | [RetroDECK Wiki](https://github.com/RetroDECK/RetroDECK/wiki) | Official documentation and guides |
| ❤️ Donations | [Donations & Licenses](https://retrodeck.readthedocs.io/en/latest/wiki_about/donations-licenses/) | Support the project and view license information |

---
