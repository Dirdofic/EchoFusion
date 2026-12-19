# EchoFusion roadmap

## Phase 0 — source and build baseline
- [ ] Import the complete EchoPod source tree and preserve its GPL-3.0-or-later license and third-party notices.
- [ ] Record the exact upstream commit used as the baseline.
- [ ] Build the development configuration and SDL2 simulator.
- [ ] Run the complete upstream test suite without functional modifications.
- [ ] Document any environment-specific build failures.

**Exit criteria:** source provenance is recorded; simulator builds; upstream tests pass.

## Phase 1 — EchoFusion identity
- [ ] Add EchoFusion product name and firmware version metadata without changing device update mechanics.
- [ ] Add a project-specific default theme that remains legible on the 320×170 panel.
- [ ] Keep all navigation compatible with the physical buttons.

## Phase 2 — carefully scoped improvements
Candidate areas, selected only after profiling:
- UI responsiveness and rendering cost.
- Library browsing and cover-flow performance.
- Playback queue and gapless edge cases.
- Equalizer usability and safe DSP tuning.
- Battery and idle-power measurements.

Each change must have a simulator test or a documented device validation plan.

## Phase 3 — device validation
- [ ] Review upstream known issues and recovery documentation.
- [ ] Establish a verified stock-firmware recovery path for the exact 8 GB device.
- [ ] Produce a checksummed test image.
- [ ] Review the image format and updater compatibility independently.
- [ ] Obtain explicit approval before any physical-device installation.

## Out of scope for the initial phases
- 512 MB model support.
- Bootloader, firmware-slot, updater, MaskROM or raw-storage changes.
- Unverified DAC register changes.
- Claims that simulator success guarantees hardware safety.
