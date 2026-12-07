![Alterum](./assets/hero.svg)

### [**📘 Alterum (v3.6.3) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# Alterum — Client Plugin & Configuration Pack (v3.6.3 · Windows 10/11 x64)

Modular client extension and configuration loader for **Alterum** (`v3.6.3`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **⬇ Official Release Package (`v3.6.3`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Alterum` download portal (`alterum-mod-v3.6.3-x64.zip`).

---

## Plugin & Loader Architecture (`Alterum` v3.6.3)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./config/`).

---

## Default Configuration Profile (`./config/alterum_mod.json`)

```json
{
  "package": "alterum-mod",
  "target": "Alterum",
  "version": "v3.6.3",
  "build_salt": "0xF0F372",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
alterum-mod/
├── config/
│   └── alterum_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── alterum_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Setup Instructions (`v3.6.3` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `alterum-mod-v3.6.3-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./config/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Alterum` (`alterum-mod`) |
| **Version** | `v3.6.3` (Build `0xF0F372`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `alterum-mod-v3.6.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `38766ef636bf55b616979404...` |
| **License** | `Apache-2.0` |

---

## Workspace & Status Console (`v3.6.3`)

![Alterum Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`alterum` · `alterum mod` · `alterum v3.6.3` · `alterum windows 11` · `alterum x64` · `alterum download` · `alterum github` · `alterum 2026` · `alterum portable` · `alterum setup` · `alterum config` · `alterum release`
