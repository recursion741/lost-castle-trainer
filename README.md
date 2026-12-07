![Lost Castle / 失落城堡](./assets/hero.svg)

### [**⬇ Open Lost Castle / 失落城堡 (v3.1.0) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# Lost Castle / 失落城堡 — Campaign Save Manager & Hotkey Suite (v3.1.0 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Lost Castle / 失落城堡** (`v3.1.0`).

> **🔗 Release Distribution (`v3.1.0`):** The verified Windows 10/11 (x64) package (`lost-castle-win64-v3.1.0-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `lost-castle-win64-v3.1.0-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./config/` and source bindings in `./core/`.

---

## Configuration & Save Modules (`Lost Castle / 失落城堡` v3.1.0)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./config/` |

---

## Default Configuration Profile (`./config/lost_castle_win64.json`)

```json
{
  "package": "lost-castle-win64",
  "target": "Lost Castle / 失落城堡",
  "version": "v3.1.0",
  "build_salt": "0x912D46",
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
lost-castle-win64/
├── config/
│   └── lost_castle_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── lost_castle_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Lost Castle / 失落城堡` (`lost-castle-win64`) |
| **Version** | `v3.1.0` (Build `0x912D46`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `lost-castle-win64-v3.1.0-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `39cbd942b5250183a966e774...` |
| **License** | `MIT` |

---

## In-App Configuration View (`v3.1.0`)

![Lost Castle / 失落城堡 Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`lost castle` · `lost castle trainer` · `lost castle v3.1.0` · `lost castle windows 11` · `lost castle x64` · `lost castle download` · `lost castle github` · `lost castle 2026` · `lost castle portable` · `lost castle setup` · `lost castle config` · `lost castle release`
