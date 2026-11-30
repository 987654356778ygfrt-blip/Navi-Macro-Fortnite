# Navi Macros v4.5.0

**Platform:** Windows 10/11, 64-bit  
**Edition:** Keyboard and mouse

## Highlights
- Four independent Instant Build binds (Wall, Floor, Stair, Cone).
- Multiple visual themes and lightweight dashboard animations.
- Shared keybind configuration and macro controls.
- Update verification primitives using Ed25519 signatures and SHA-256.

## Release assets
The Windows executable and signed update manifest must be attached to the GitHub Release tagged `v4.5.0`.

## Important
The v4.5.0 source currently contains manifest verification and verified-download helper functions, but the desktop application does not yet call an update-check flow. Publishing release assets alone will not enable automatic updates; that application integration still needs to be implemented and tested.
