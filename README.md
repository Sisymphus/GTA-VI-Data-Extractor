# GTA6 Catalog Extractor (unofficial fork of vicerpf)

One-click tool that reads **names and item data from your own copy of GTA VI** (Xbox Series build, 1.0.2.1, run on PC with VIctory) and packs them into a small `catalog_out.zip`: clothing, hair, makeup, tattoos, weapons, vehicles and every other item a character can use.

Made to feed save-game editors (outfit / weapon / vehicle catalogues with real names that match the game's item codes). **No game files, keys or assets are in this repo, and nothing is uploaded anywhere.** The game folder is only read, never modified.

> Unofficial and modified. Not affiliated with Rockstar Games, Take-Two, or the original authors. You need to own a legitimate copy of the game. Use at your own risk.

## What it extracts

| Source | Output in `catalog_out.zip` |
|---|---|
| `story000.rpf` -> `data/itemdatabase/*.zmt` (vicerpf `catalog`) | `itemdatabase/*.zmt`: clothes, hair, makeup, tattoos, weapons and parts, vehicle parts, other items |
| `data.rpf` -> `data/lang/american_final.rpf` | `text/*.json`: English text tables (item names) |
| SixNG (optional) | `peds/` Lucia and Jason wardrobe parts and look, `weapons/`, `vehicles/`, `handling/`, `sixng/` |
| the tool itself | `report.txt`, `log.txt`: what worked and what failed |

Only small JSON / text / `.zmt` files are packed (no models, textures or audio).

## Use (Windows) - one exe

1. Get **GTA6-Catalog-Extractor.exe** from **Actions -> build-windows -> Artifacts -> GTA6-Catalog-Extractor-windows** (see "Build" below). It already contains vicerpf and SixNG; no Python, no Rust, nothing else to put next to it.
2. Double-click it. A window asks for the game folder (the one with `game_scarlett_master.exe`).
3. Wait. A status line shows an estimated percent, elapsed time and estimated time left (estimates; they get better after the first run, which saves `timing.json`). The first run also builds a names list from your game (10-30+ minutes, once).
4. Results appear next to the exe: `catalog_out.zip` (and the `catalog_out` folder). If something fails, `log.txt` and `report.txt` inside say why.

Or from a command prompt: `GTA6-Catalog-Extractor.exe "D:\Path\To\GTA6"`.

Windows SmartScreen / antivirus may warn about an unsigned PyInstaller exe; the full source is in this repo.

## Build

Upload `GTA6-Catalog-Extractor-source.zip` (as is, do not unzip) to a GitHub repo together with `.github/workflows/build.yml`, then run the **build-windows** workflow. It builds vicerpf and SixNG on Windows and bundles everything into one exe. Locally: `cargo build --release -p vicerpf`, `cd sixng && cargo build --release -p sixng-cli --no-default-features`, then `pyinstaller --onefile` on `extract_all.py` with both exes via `--add-binary`.

## What was changed from upstream

`src/main.rs` (new `catalog` command), plus the added `extract_all.py`, `EXTRACT.bat`, the workflow, docs and the bundled `sixng/` source. Details in [NOTICE-FORK.txt](NOTICE-FORK.txt). The original README is kept as [README-vicerpf-upstream.md](README-vicerpf-upstream.md).

## Status

Compiles (`cargo check`). The Python orchestration was tested only against stand-in tools, **not yet against real game files**. The item-database file is read by vicerpf as a schema only; decoding the item entries is done separately.

## Credits and licences

- **vicerpf** by 0x000NULL: https://github.com/0x000NULL/vicerpf, MIT (see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). This repo is a modified fork.
- **SixNG** by holdmysocks: https://github.com/holdmysocks/SixNG, GPL-3.0. Source is included in `sixng/` and bundled into the exe, so the combined exe is GPL-3.0.
- Item-database knowledge from **Save Garage** by NotHGM (GPL-3.0): https://github.com/NotHGM/save-garage

---

## Ringkasan (Indonesia)

Tool buat ngambil data nama item (pakaian, rambut, tato, senjata, kendaraan, dll) dari game GTA VI **punya lu sendiri**, jadi `catalog_out.zip` kecil. Nggak ada file game di repo ini dan nggak ada yang di-upload. Cara pakai: ambil build dari tab Actions, install Python, (opsional) taruh `sixng.exe` di folder yang sama, jalanin `EXTRACT.bat "D:\path\game"`. Belum dites di file game asli.
