# Modular RoboRace / RoboSoccer / RoboWar Bot

> **One-line pitch:** A convertible 4WD mobile robot that runs bare for RoboRace and accepts a removable front metal claw for RoboSoccer and RoboWar—powered by OG555 (500 RPM, 45 Ncm) motors on a 3S pack.

![Status](https://img.shields.io/badge/Status-Field_Tested-brightgreen)
![Power](https://img.shields.io/badge/Battery-3S_LiPo-orange)
![Radio](https://img.shields.io/badge/Control-FlySky_FS--i6S-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

<p align="center">
  <img src="media/hero-bot.jpg" alt="Modular bot overview" width="720"/>
</p>

## Modular Modes
| Mode | Attachment | Setup Notes |
| :--- | :--- | :--- |
| **RoboRace** | None (bare chassis) | Lowest nose weight and highest agility on tracks |
| **RoboSoccer** | Front metal claw | Ball control, trapping, and pushing |
| **RoboWar** | Front metal claw | Grappling/ramming (verify event class rules & weapon limits) |

## Key Hardware & Fasteners
- **Motors:** OG555, 500 RPM, ~45 Ncm torque
- **Mounting:** 3 mm aluminum L-brackets fastened with **M3 × 10 mm** screws
- **Drivetrain:** **6 mm hex couplings** + **85 mm rubber wheels** locked with **M4** screws
- **ESCs & Radio:** Electrocraze 20A ESCs controlled via **FlySky FS-i6S**
- **Battery:** 3S pack

See the full breakdown in [`hardware/bom.csv`](hardware/bom.csv).

## Wiring & Safety Notes
- Add your exact wiring diagram in `hardware/schematics/`.
- **Threadlocker & checks:** Use medium threadlocker (where appropriate) on M3/M4 motor and hub screws; verify ESC current headroom during stalled claw/pushing tests.
- **LiPo safety:** Inspect balance leads, fuse/XT connector integrity, and temperature after RoboWar/RoboSoccer runs.
