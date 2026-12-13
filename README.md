# DragonsDogma‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-dc2626?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-db2777?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0d9488?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-e11d48?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

*Enhancing your adventure in **Dragon’s Dogma** through configurable, community‑driven enhancements.*

---

## 🎯 Design Goals

The primary ambition of **DragonsDogma‑Cheats** is to give players a **transparent**, **safe**, and **customisable** way to modify in‑game parameters while preserving the spirit of the original experience. The project is built around a few core principles:

| Goal | Why it matters | How we achieve it |
|------|----------------|-------------------|
| **Clarity** | Players should instantly understand what each tweak does. | All configuration files are heavily commented, and every option is exposed through a human‑readable JSON schema. |
| **Stability** | Modifications must not corrupt save files or cause crashes. | The engine validates input against strict type constraints and runs a sandboxed test suite on every commit. |
| **Extensibility** | The community should be able to add new features without rewriting the core. | A plugin‑oriented architecture lets contributors drop a single Python module into the `plugins/` folder and have it automatically discovered. |
| **Cross‑Platform Compatibility** | The game runs on Windows, Linux (via Proton), and consoles (via official mod support). | The codebase is pure Python 3.10+ with optional C extensions for performance‑critical paths, and all file I/O uses platform‑agnostic abstractions. |
| **Transparency & Open Development** | Users must trust the tool and see exactly what it does. | The repository is fully open‑source under the MIT license, and every change is reviewed publicly through pull requests. |

These goals shape every line of code, documentation, and test in the repository.

---

## 📁 Project Layout

Below is the current directory tree, annotated to explain the purpose of each top‑level component.

```
DragonsDogma-Cheats/
├─ .github/ # GitHub workflows, issue templates, and contribution guidelines
│ ├─ workflows/ # CI pipelines (lint, tests, packaging)
│ └─ ISSUE_TEMPLATE.md
├─ docs/ # Detailed user guides, API reference, and design notes
│ ├─ installation.md
│ ├─ configuration.md
│ ├─ plugin_development.md
│ └─ faq.md
├─ dragonsdogma_cheats/ # Core Python package (importable as `dragonsdogma_cheats`)
│ ├─ __init__.py
│ ├─ core/ # Engine that reads/writes game data
│ │ ├─ loader.py
│ │ ├─ validator.py
│ │ └─ serializer.py
│ ├─ plugins/ # Built‑in plugins (e.g., stamina‑boost, enemy‑level‑scale)
│ │ ├─ __init__.py
│ │ ├─ stamina_boost.py
│ │ └─ enemy_scale.py
│ ├─ utils/ # Helper functions (logging, path handling, cross‑platform utils)
│ │ ├─ logger.py
│ │ └─ platform.py
│ └─ config/ # Default configuration files (JSON schema + examples)
│ ├─ schema.json
│ └─ default.json
├─ tests/ # Unit‑ and integration‑tests executed by CI
│ ├─ core/
│ ├─ plugins/
│ └─ fixtures/
├─ scripts/ # Helper scripts for packaging, release automation, and data extraction
│ ├─ build_dist.py
│ └─ extract_game_data.py
├─ .gitignore
├─ LICENSE # MIT License
├─ pyproject.toml # Build system configuration (PEP 517/518)
├─ README.md # <‑‑ you are reading it now
└─ requirements.txt # Runtime dependencies
```

*Key takeaways*

- **`dragonsdogma_cheats/core`** contains the engine that safely interacts with the game’s data files.
- **`dragonsdogma_cheats/plugins`** is the first‑stop for built‑in enhancements, but any third‑party plugin placed here (or in a user‑specified directory) will be auto‑loaded.
- **`docs/`** holds the full user‑facing documentation; the README provides a high‑level overview, while the markdown files go deeper.

---

## 🛠️ How It Works

### 1. Loading the Game State

When the CLI (`ddc`) is launched, the **loader** module scans the default save‑folder (or a path supplied via `--save-dir`). It performs the following steps:

1. **Detect Platform** – Uses `dragonsdogma_cheats.utils.platform` to resolve the correct directory layout for Windows, Linux, or macOS.
2. **Checksum Validation** – Computes SHA‑256 hashes of each save file and compares them against a stored manifest to ensure the files have not been tampered with outside the tool.
3. **Deserialization** – The binary format is parsed into a hierarchy of Python objects (e.g., `Character`, `InventoryItem`, `WorldState`). This step is completely reversible; the original binary can be re‑generated without loss.

The result is a **`GameState`** object that lives in memory for the duration of the session.

### 2. Applying Modifications

Modifications are expressed as **operations** defined in JSON. A typical entry looks like:

```json
{
 "target": "player.attributes.strength",
 "action": "set",
 "value": 150
}
```

The **validator** reads the JSON schema (`config/schema.json`) and checks each operation for:

- Correct data type (`int`, `float`, `bool`, `list`, etc.).
- Valid path inside the `GameState` hierarchy.
- Allowed range (e.g., strength must be between 1 and 999).

If validation passes, the **serializer** mutates the in‑memory `GameState`. Plugins can register custom actions (e.g., `multiply`, `randomize`) by exposing a function that conforms to the `ActionHandler` protocol.

### 3. Writing Back to Disk

After all modifications are applied, the `serializer` converts the `GameState` back to the game’s binary format. Before overwriting the original file, it:

- **Creates a Backup** – A timestamped copy (`save001.backup_20261213_1015.sav`) is placed in a hidden `.ddc_backups` folder.
- **Performs a Post‑Write Integrity Check** – Re‑loads the newly written file and verifies that the intended changes are present and that no unrelated data was altered.

Only when the integrity check succeeds does the tool replace the original save file.

### 4. Command‑Line Interface

The user interacts through a concise CLI:

```bash
ddc apply --config my_mods.json # Apply a custom configuration file
ddc list # Show currently loaded plugins
ddc backup --all # Create backups for every save slot
ddc restore --slot 3 --timestamp 20261213 # Restore a specific backup
ddc plugin enable stamina_boost # Turn a built‑in plugin on/off
```

The CLI is built with `argparse` and offers auto‑completion for shells that support it (bash, zsh, fish).

---

## 🧩 Extending the Framework

### Adding a New Plugin

1. **Create a Python module** inside `dragonsdogma_cheats/plugins/` (or any folder on `PYTHONPATH`).
2. **Define a class** that inherits from `BasePlugin` and implements the required methods:

```python
from dragonsdogma_cheats.core import BasePlugin, GameState

class MyAwesomePlugin(BasePlugin):
    name = "my_awesome_plugin"
    description = "Adds a dynamic weather system based on in‑game time."

    def activate(self, state: GameState) -> None:
        # Called once when the plugin is enabled
        self._hook_weather(state)

    def _hook_weather(self, state: GameState) -> None:
        # Example: modify the world’s weather timer
        state.world.weather_timer = (state.world.time_of_day * 42) % 3600
```

3. **Register actions** (optional) if you want the plugin to expose new JSON actions:

```python
    @staticmethod
    def action_set_weather(state: GameState, value: str) -> None:
        state.world.weather = value
```

4. **Add a `plugin.yaml` manifest** (optional) to describe metadata, dependencies, and default configuration.

```yaml
name: my_awesome_plugin
version: "0.1.0"
requires:
 - dragonsdogma_cheats>=1.0.0
```

5. **Update Documentation** – Add a section in `docs/plugin_development.md` describing the new plugin’s purpose and usage.

The framework will automatically discover any subclass of `BasePlugin` on start‑up and make it available through the CLI (`ddc plugin enable my_awesome_plugin`).

### Contributing to Core Features

If you wish to modify the core engine (e.g., add support for a new save‑file version):

- **Fork the repository** and create a feature branch.
- Follow the **PEP‑8** style guide; the project enforces linting via `ruff`.
- Add **unit tests** under `tests/core/` that cover the new parsing logic.
- Update the **JSON schema** to reflect any new fields.
- Submit a **pull request** with a clear description and reference to an open issue.

All contributions are welcomed, provided they respect the design goals listed above.

---
