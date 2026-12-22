# Decisions

- 2026-11-15 — Donkey is a fresh rewrite, not a fork of an earlier Firefox-on-ROCKNIX installer. That project had no licence, so starting from our own code lets Donkey be MPL-2.0 and public (LICENSE).
- 2026-11-15 — `install.sh` downloads Mozilla's unmodified Firefox at install time. We never build, modify or redistribute Firefox, for trademark and redistribution reasons (AGENTS.md "Legal lines").
- 2026-11-15 — The name is "Donkey" (**Don**'t have a **key**board). Firefox never appears in the name, the port name or the logo, and the app id stays `--name Donkey` (AGENTS.md).
- 2026-11-15 — The keyboard is wvkbd at a pinned tag plus our patches, GPL-3.0, shipped with its source in `keyboard/`. The patched tree is never vendored (keyboard/README.md).
- 2026-11-15 — The larger handheld UI comes from profile defaults (`user.js`: devPixelsPerPx 2, touch density) and `userChrome.css`, not from a modified build (app/profile).
- 2026-11-15 — Distribution goes through portmart's catalog, and other apps run inside Donkey through `launch.sh` with per-app profile, controller and scale, one session at a time (e0e33e5, README).
- 2026-11-15 — Extra Firefox windows open as tabs, and Donkey follows Firefox's self-restarts (8f86def).
- 2026-11-15 — The icon is a voxel donkey head meshed by VOXEL GT's engine, variant D of four (c2ee23c, art/render.mjs).
- 2026-11-19 — WebGPU apps go to Quiote (Google's Chrome), not Donkey. Donkey stays the browser for browsing, keyboard included (mercurious/quiote).
