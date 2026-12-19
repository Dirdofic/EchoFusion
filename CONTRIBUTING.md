# Contributing to EchoFusion

## Scope
EchoFusion targets the FiiO / SNOWSKY Echo Mini **8 GB** only.

## Before changing code
1. Read the upstream README and the relevant files in `docs/`.
2. Read upstream `docs/known-issues.md`, `docs/architecture.md`, `docs/device-recovery.md` and `docs/device-install.md`.
3. Keep changes small and isolated.
4. Preserve GPL and third-party notices.

## Validation
- Build the development configuration.
- Run the full test suite.
- Run the SDL2 simulator for UI changes.
- Describe tests that cannot be run in the current environment.

## Safety
Do not modify flashing, updater, bootloader, firmware slots, MaskROM or recovery code without a separate design review. Never recommend installing an unvalidated image on a physical player.
