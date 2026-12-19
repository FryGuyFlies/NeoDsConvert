[![Build and Audit NeoDsConvert](https://github.com/FryGuyFlies/NeoDsConvert/actions/workflows/build.yml/badge.svg)](https://github.com/FryGuyFlies/NeoDsConvert/actions/workflows/build.yml)

# NeoDsConvert (Modern MAME & Homebrew Edition)

Converts Neo Geo `.zip` ROM archives (plus `neogeo.zip` BIOS files) into `.neo` images for **NeoDS** on Nintendo DS, supporting legacy **MAME 0.118** sets alongside **MAME 0.289+** arcade sets and **MAME `hash/neogeo.xml`** homebrew releases.

## Key Improvements

- **Multi-Revision MAME ROM Matching (0.118 through 0.289+):** Checks legacy MAME 0.118 definitions first, then falls back to modern MAME ROM definitions (`*_m289`, `*_m<ver>`, `*_rev<ver>`).
- **Modern BIOS Support:** Recognizes both legacy (`ng-lo.rom`, `ng-sfix.rom`, `ng-sm1.rom`) and modern (`000-lo.lo`, `sfix.sfix`, `sm1.sm1`, MVS/AES/UniBIOS) `neogeo.zip` dumps.
- **Homebrew & Aftermarket Support (`hash/neogeo.xml`):** Includes native drivers for *Xeno Crisis*, *GladMort*, *Kraut Buster*, *Treasure of the Caribbean*, *Bang Bang Busters*, *Hypernoid*, *Double Dragon One*, *Violent Vengeance*, *Project Neon*, and more.
- **Variant Filter CLI Flags:** `--primary-only`, `--no-bootlegs`, `--no-prototypes`, `--no-regional`, `--no-decrypted`, `--no-uncensored`.
- **Zero New Prerequisites:** Compiles with standard C++ and `zlib` (`-lz`). All driver tables are pure C++ `.inc` files.

## Caveats & Testing Status

- **Modern MAME `.zip` Sets Mostly Untested:** While ROM definitions and fallback matching are updated through MAME 0.289+, the vast majority of modern `.zip` arcade sets have not yet been individually converted and verified on real Nintendo DS hardware or in NeoDS.
- **Homebrew Compatibility Requires Verification:** Homebrew and aftermarket entries generated from `hash/neogeo.xml` are experimental and must be tested against current NeoDS builds. As seen with releases like *The Eye of Typhoon* (`etyphoon` / `teot`), custom mapper behavior, large ROM sizes, or unemulated Neo Geo hardware features can prevent converted `.neo` files from booting or running properly in NeoDS.
- **Bug Reports Welcome:** If you test a modern MAME revision or homebrew `.neo` image on hardware or emulator, please open an issue with the set name, MAME version, and behavior observed.

## Building & Usage

```bash
make
./bin/NeoDsConvert
```

## Updating for Future MAME Releases (Optional Maintainer Script)

```bash
python3 scripts/sync_mame_neogeo.py --audit-only
python3 scripts/sync_mame_neogeo.py --tag mame0295
```

## Credits & Attribution

- **Ben Ingram:** Original creator of **NeoDS** and `NeoDsConvert` for Nintendo DS (2007–2008).
- **Yardape8000 & NightScript:** Preserved and maintained the open-source NeoDS 2.0 codebase that made community updates possible.
- **RocketRobz & the DS-Homebrew Team:** Ongoing community maintenance of [DS-Homebrew/NeoDS](https://github.com) and the [DS-Homebrew Wiki](https://ds-homebrew.com).
- **MAME Team:** Upstream Neo Geo driver definitions (`neodrvr.cpp`) and software list data (`hash/neogeo.xml`).
- **Gilles Vollant & Jean-loup Gailly / Mark Adler:** `Minizip` and `zlib` archive handling libraries.
