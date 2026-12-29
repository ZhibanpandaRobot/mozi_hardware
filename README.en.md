# MOZI Hardware and Mechanical Design

[中文](README.md) | English

[MOZI product website](https://www.zhibanpanda.com/mozi) · [Zhiban Panda company website](https://www.zhibanpanda.com/) · [ZhibanpandaRobot on GitHub](https://github.com/ZhibanpandaRobot)

[English documentation](docs/en/index.md) · [中文文档索引](docs/zh/索引.md)

## About MOZI

MOZI is a desktop-sized bipedal humanoid robot development platform from Zhiban Panda for robotics education, maker projects, and motion control research.

<p>
  <img src="docs/media/mozi_pose_1.jpg" alt="MOZI product photo: pose one" width="32%">
  <img src="docs/media/mozi_pose_2.jpg" alt="MOZI product photo: pose two" width="32%">
  <img src="docs/media/mozi_pose_3.jpg" alt="MOZI product photo: pose three" width="32%">
</p>

This repository contains 3D-printable structural parts and mechanical assembly, hardware wiring, and power-on documentation for the MOZI biped robot. The hardware guide covers **Arduino UNO Q with the MOZI V3.0 servo adapter board**, 19 servos, and 15 cm wiring. Check that the parts, hardware, and manuals match before use; a manual version does not necessarily identify the complete robot hardware revision.

### Robot demos

| Walking | Stand-up |
| :---: | :---: |
| ![Walking](docs/media/mozi_walk.gif) | ![Stand-up](docs/media/mozi_standup.gif) |
| MOZI demonstrating its walking gait | MOZI getting up from the ground |

| Running | Standing long jump |
| :---: | :---: |
| <img src="docs/media/mozi_run.gif" alt="Running" width="270"> | <img src="docs/media/mozi_long_jump.gif" alt="Standing long jump" width="270"> |
| MOZI running at speed | MOZI jumping forward from a standstill |

| Side flip | Backflip |
| :---: | :---: |
| <img src="docs/media/mozi_side_flip.gif" alt="Side flip" width="270"> | <img src="docs/media/mozi_backflip.gif" alt="Backflip" width="270"> |
| MOZI performing a side flip | MOZI performing a backflip |

| Horizontal bar hang | Kick |
| :---: | :---: |
| <img src="docs/media/mozi_bar_hang.gif" alt="Horizontal bar hang" width="270"> | <img src="docs/media/mozi_leg_kick.gif" alt="Kick" width="270"> |
| MOZI hanging from a horizontal bar | MOZI demonstrating a kick |

See [asset provenance](THIRD_PARTY_NOTICES.md) for the source and scope of use of the product photos and GIFs. More demos are available on the [MOZI product page](https://www.zhibanpanda.com/mozi).

## Getting started

> **Required reading before installation:** Read the entire [MOZI Runtime Wiki](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki) carefully before you begin.

1. Read the [3D printing guide](model/打印指南.md) (Chinese). Select the 3MF projects or arrange the STL parts for your printer.
2. **Before assembling the robot**, follow the instructions in the [MOZI Runtime Wiki](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki) to verify that you have flashed the system image, assigned the correct ID to each servo, and completed all other preparation steps.
3. Use the [robot assembly manual](assemble/墨子机器人v1.0_装机指导手册.pdf) (Chinese) to prepare parts, servos and tools and assemble the robot. Verify compatibility with your parts and hardware first.
4. Read the [V3.0 hardware assembly and power-on guide](assemble/MOZI_硬件_V3.0装配与上电指南.pdf) (Chinese), including wiring, pre-power checks and charging instructions. Securely support the robot with its feet off the ground for the first power-on.
5. For simulation and reinforcement learning, see [mozi_rl](https://github.com/ZhibanpandaRobot/mozi_rl). Verify model and hardware versions before combining projects.

## Contents

| Path | Description |
| --- | --- |
| [`model/`](model/) | 20 STL part files, including a zeroing tool, two 3MF print projects, and printing notes |
| [`assemble/`](assemble/) | Robot assembly manual and V3.0 hardware assembly and power-on guide (PDFs) |
| [`docs/`](docs/) | Chinese and English documentation indexes, plus product photos and demo GIFs used by the READMEs |

### Assembly documents

The assembly documents are currently available in Chinese only. English versions are planned for a future update.

| Document | Contents and scope |
| --- | --- |
| [MOZI robot v1.0 assembly manual](assemble/墨子机器人v1.0_装机指导手册.pdf) | Mechanical assembly instructions, including servo preparation, part installation and final checks. The filename identifies the manual as v1.0; hardware compatibility must be confirmed. |
| [Online assembly guide video](https://www.bilibili.com/video/BV1nqCazJExA/?share_source=copy_web&vd_source=abc19830a401031f8a6c417236d9198e) | Bilibili online mechanical assembly demonstration |
| [MOZI hardware V3.0 assembly and power-on guide](assemble/MOZI_硬件_V3.0装配与上电指南.pdf) | V3.0 servo adapter board wiring, pre-power checks, initial power-on and charging. |

> Pages of the robot assembly manual are marked “Confidential”. Before public release, the rights holder must confirm permission to distribute the file and its contents; see [asset provenance](THIRD_PARTY_NOTICES.md).

`X2` in a part name means two copies are needed. `MOZI_PLATE_2-DISK.3mf` uses mixed-material supports across two plates; `MOZI_PLATE_ALL.3mf` uses same-material supports on one plate. The projects target an H2C with a 325 × 320 × 320 mm³ build volume. Check printer compatibility, orientations and slicer settings before printing; smaller printers can arrange the STL files individually. See the printing notes for material recommendations.

## Safety

Use the guide's diagrams and servo IDs rather than identifying connectors by color or size. Before handling wiring, turn off the robot and disconnect the battery and all USB cables. Support the robot securely with its feet clear of the ground during initial power-on; keep fingers clear of joints.

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

- **Original 3D models are for non-commercial use only.** Selling model files, commercial manufacturing, paid printing, and selling printed parts or robot kits require prior written permission from the rights holders. See the [original 3D model license](model/LICENSE.md).
- **Original documentation** remains under [GNU GPL v3.0](LICENSES/GPL-3.0.txt). See the [licensing scope](LICENSE) and [asset provenance](THIRD_PARTY_NOTICES.md) for third-party material and assets whose rights need verification.
