![AIM INDICATOR banner](aim-indicator-banner.png)

# 🎯 AIM INDICATOR

<p align="center">
  <a href="https://github.com/gameboxajju-arch/AIM-INDICATOR-/releases/latest"><strong>⬇️ Download latest release</strong></a> ·
  <a href="#installation">📥 Installation</a> ·
  <a href="#screenshots">🖼️ Screenshots</a> ·
  <a href="#support">🛠️ Support</a>
</p>

A lightweight combat-awareness mod adapted from an existing Minecraft Java mod for **Starling**.

When your crosshair is aimed at a player or mob, **AIM INDICATOR highlights it red**, giving you a clear visual cue that you are targeting an entity.

## ✨ Features

- 🎯 **Red target indicator** — highlights the crosshair when aiming at a player or mob.
- 📏 **Reach awareness** — distinguishes between targets within and beyond three blocks of reach.
- 👀 **Simple visual feedback** — makes it easier to recognize when an entity is being targeted.
- 🌅 **Sunrise (Starling) support** — distributed for the Sunrise environment on Starling.

## 🧩 Compatibility

| Detail | Information |
| --- | --- |
| Game | Minecraft 26.3 |
| Platform | Starling 0.9.3 |
| Mod format | Starling mod |
| Origin | Adapted from an existing Java mod for Starling |

> This repository contains the Starling version. It is not distributed as a standalone Java mod.

## 📋 Requirements

- Minecraft 26.3.
- Starling 0.9.3.
- A release of AIM INDICATOR that is compatible with this environment. Other Minecraft or Starling versions have not been confirmed.

## 📥 Installation

### ⚡ Quick start

1. Download the .smod file from the [latest release](https://github.com/gameboxajju-arch/AIM-INDICATOR-/releases/latest).
2. Import it through Starling's mod installation flow.
3. Enable AIM INDICATOR for your Minecraft instance.
4. Launch the game and aim at a player or mob.

For the longer walkthrough and troubleshooting tips, see the [installation guide](docs/INSTALLATION.md).

## ⚙️ How it works

Aim your crosshair at a player or mob. The indicator changes to red when an entity is targeted.

The reach examples below show the difference between the two displayed states:

## 🎬 Gameplay demo

![AIM INDICATOR gameplay demonstration](aim-indicator-demo.gif)

## 🖼️ Screenshots

### ✅ Hittable

The player is within three blocks of reach and can be hit.

![Hittable — player within three blocks](Screenshot_20261229_103639_io.github.juanluci.starling.jpg)

### ❌ Not Hittable

The player is more than three blocks away and is outside the stated hit range.

![Not Hittable — player farther than three blocks](Screenshot_20261229_103852_io.github.juanluci.starling.jpg)

## ⬇️ Downloads

Get the latest available build from [GitHub Releases](https://github.com/gameboxajju-arch/AIM-INDICATOR-/releases). Check the release notes for compatibility information and any version-specific instructions.

## 📚 Project documentation

- [🧩 Compatibility](docs/COMPATIBILITY.md)
- [📥 Installation guide](docs/INSTALLATION.md)
- [❓ Frequently asked questions](docs/FAQ.md)
- [📝 Changelog](CHANGELOG.md)
- [🚀 Release checklist](docs/RELEASING.md)
- [🤝 Contributing guide](CONTRIBUTING.md)
- [🔐 Security policy](SECURITY.md)
- [📦 Release notes configuration](.github/release.yml)

## 🛠️ Support

- 🐛 **Bug report:** [Report a problem](https://github.com/gameboxajju-arch/AIM-INDICATOR-/issues/new?template=bug_report.yml)
- 💡 **Feature request:** [Suggest an improvement](https://github.com/gameboxajju-arch/AIM-INDICATOR-/issues/new?template=feature_request.yml)
- ❓ **FAQ:** Read the [frequently asked questions](docs/FAQ.md).

## 🤖 Automation

The repository checks workflow runs on pushes and pull requests targeting main. It verifies required files and local README links. The package-validation workflow checks the .smod ZIP archive, verifies required package files, and generates a SHA-256 checksum artifact. Neither workflow launches Minecraft or proves in-game behavior.

GitHub release notes are grouped by change type using [.github/release.yml](.github/release.yml). See the [release checklist](docs/RELEASING.md) before publishing a release.

## 🙌 Credits and license

Created and maintained by **Azhar** for the Starling community.

AIM INDICATOR includes an adaptation of **Crosshair Indicator** by **SwimmingDog1** and **MGC8**, originally released under **CC0-1.0**. The original CC0-1.0 material remains public domain. Azhar's additions and changes are covered by the separate terms in the [LICENSE](LICENSE) file.

---

<p align="center">
  <sub>Made for the Starling community · Project: AIM INDICATOR</sub>
</p>