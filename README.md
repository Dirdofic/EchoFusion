# EchoFusion

Custom firmware project for the **FiiO / SNOWSKY Echo Mini 8 GB**.

EchoFusion is being developed as a community firmware based on the open-source [EchoPod](https://github.com/BasilSkyWalk/echopod) project. It targets the device's 320×170 RGB565 display and physical controls. It is not an Android application and is not affiliated with FiiO.

## Project status

**Early development — no installable EchoFusion firmware is published yet.**

The first milestone is to establish a reproducible upstream baseline, build the desktop simulator, and run the existing tests before making functional changes.

## Target hardware

- FiiO / SNOWSKY Echo Mini, **8 GB model only**
- Rockchip RKnano platform
- 320×170 RGB565 display
- Physical playback, menu, back, power and volume controls
- CS43131 audio DAC

The 512 MB model is outside the initial project scope.

## Development principles

1. Preserve upstream copyright and third-party license notices.
2. Keep hardware access behind the existing HAL.
3. Validate changes in the simulator and automated tests first.
4. Do not change bootloader, firmware slots, updater, MaskROM or recovery procedures in early milestones.
5. Never treat a simulator build as proof that a firmware image is safe to install.
6. No physical-device flashing without a separately reviewed release and explicit user approval.

## Upstream

The initial codebase is intended to be based on [BasilSkyWalk/EchoPod](https://github.com/BasilSkyWalk/echopod), licensed GPL-3.0-or-later. See the upstream repository for its complete source, license, build instructions, hardware documentation and known issues.

**Important:** this repository currently contains project documentation only. The EchoPod source tree has been imported at the pinned revision documented in UPSTREAM_BASELINE.md. The simulator build and test baseline still needs validation. Do not flash firmware from this repository.

## Planned milestones

See [ROADMAP.md](docs/ROADMAP.md).

## License

The intended project license is GPL-3.0-or-later, consistent with the upstream codebase. The full license and all third-party notices must accompany the source import.
