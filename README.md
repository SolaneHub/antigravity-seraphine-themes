# Antigravity — Seraphine Themes

A complete paired collection of **40 League of Legends Seraphine UI themes** for **Antigravity**: **20 Dark** + **20 Light** variants covering **14 PC skins** (including all three K/DA ALL OUT forms, T1 Worlds, and Heartsong) and **6 Wild Rift exclusives**.

| Dark Pack | Light Pack |
| :---: | :---: |
| <img src="seraphine-themes/assets/logo.png" width="128" alt="Seraphine Themes Dark" /> | <img src="seraphine-themes-light/assets/logo.png" width="128" alt="Seraphine Themes Light" /> |
| **[`seraphine-themes/`](seraphine-themes/)** | **[`seraphine-themes-light/`](seraphine-themes-light/)** |
| 20 Dark-mode themes · Lunari edition | 20 Light-mode themes · Solari edition |

> Antigravity enforces a limit of **32 themes per plugin**, which is why the 40 paired themes are cleanly packaged as two companion plugins sharing identical preset labels (`Settings > Appearance > Preset`).

## Highlights

- **Native 4K–8.5K Home splash art** (`assets/hd/*.jpg`, every file `<= 3.54 MiB` under Antigravity's `4 MiB` raster limit).
- **Borderless, animated Chat SVGs** (`assets/*-chat.svg`, every file `<= 512 KiB`): soft ambient lighting and **52 independently timed, non-repeating particles** (`stars`, `petals`, `bubbles`, or `embers`) using `opacity`-only keyframes with negative delays and full `prefers-reduced-motion` support.
- **Eye-friendly WCAG AA+ Light pack:** muted paper/linen surfaces (`L ≈ 0.80`, cards `L ≈ 0.87`, zero pure `#ffffff` glare) with every UI and status token calibrated to **`>= 4.5:1`** contrast even over worst-case dark splash pixels.
- **Instant preset scanning:** short, icon-prefixed English labels ordered logically by skin line and platform (`01-classic` … `20-wr-summer-party`).

## Included Skins (20 × Dark & Light)

- **PC (14):** `Classic`, `K/DA Indie`, `K/DA Rising Star`, `K/DA Superstar`, `Graceful Phoenix`, `Ocean Song`, `Prestige Ocean Song`, `Star Guardian`, `Faerie Court`, `Battle Dove`, `Dumpling Darlings`, `Firecracker`, `T1`, `Heartsong`
- **Wild Rift Exclusives (6):** `Crystal Rose · WR`, `Garden Party · WR`, `Mythmaker · WR`, `Petals of Spring · WR`, `Prestige Petals · WR`, `Summer Party · WR`

See [`seraphine-themes/README.md`](seraphine-themes/README.md) and [`seraphine-themes-light/README.md`](seraphine-themes-light/README.md) for full visual galleries, resolutions, and hex palettes.

## Download & Install

### Option 1 — Install with Antigravity (Copy & Paste)

Just paste one of these prompts directly into **Antigravity** and let it handle everything automatically:

**Install Both Packs (Dark + Light — 40 themes):**

```text
Install both Seraphine theme packs (Dark and Light) from https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest/download/seraphine-themes-all.zip into my Antigravity global plugins directory (~/.gemini/config/plugins/ on macOS/Linux or %USERPROFILE%\.gemini\config\plugins\ on Windows), remove the temporary zip afterward, verify both plugin.json files are valid, and share the customization:// links so I can apply a theme.
```

**Install Dark Pack Only (20 themes):**

```text
Install the Seraphine Dark theme pack from https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest/download/seraphine-themes-dark.zip into my Antigravity global plugins directory (~/.gemini/config/plugins/ on macOS/Linux or %USERPROFILE%\.gemini\config\plugins\ on Windows), remove the temporary zip afterward, verify plugin.json is valid, and share the customization:// link so I can apply a theme.
```

**Install Light Pack Only (20 themes):**

```text
Install the Seraphine Light theme pack from https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest/download/seraphine-themes-light.zip into my Antigravity global plugins directory (~/.gemini/config/plugins/ on macOS/Linux or %USERPROFILE%\.gemini\config\plugins\ on Windows), remove the temporary zip afterward, verify plugin.json is valid, and share the customization:// link so I can apply a theme.
```

### Option 2 — Quick Download (Manual)

Download the ready-to-install ZIP archive from the **[Latest Release](https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest)**:

| Package | Contents | Size | Direct Download |
| :--- | :--- | :---: | :---: |
| **Dark Pack** | `seraphine-themes/` (20 Dark themes · `v4.0.0`) | ~40 MB | [Download `seraphine-themes-dark.zip`](https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest/download/seraphine-themes-dark.zip) |
| **Light Pack** | `seraphine-themes-light/` (20 Light themes · `v1.0.0`) | ~40 MB | [Download `seraphine-themes-light.zip`](https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest/download/seraphine-themes-light.zip) |
| **Complete Bundle** | Both Dark & Light packs (40 themes) | ~79 MB | [Download `seraphine-themes-all.zip`](https://github.com/SolaneHub/antigravity-seraphine-themes/releases/latest/download/seraphine-themes-all.zip) |

Extract the downloaded folder(s) into your Antigravity global plugins directory:

- **macOS / Linux:** `~/.gemini/config/plugins/`
- **Windows:** `%USERPROFILE%\.gemini\config\plugins\`

### Option 3 — Clone with Git

```bash
git clone https://github.com/SolaneHub/antigravity-seraphine-themes.git
cp -R antigravity-seraphine-themes/seraphine-themes ~/.gemini/config/plugins/
cp -R antigravity-seraphine-themes/seraphine-themes-light ~/.gemini/config/plugins/
```

Then open **Customizations / Plugins**, select a theme card, and click **Apply** (or switch anytime under **Settings > Appearance > Preset**).

## Disclaimer

This is an unofficial fan-made theme pack. Seraphine and all League of Legends / Wild Rift splash art and icons are © Riot Games, Inc.
