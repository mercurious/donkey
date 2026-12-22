# HANDOFF: Donkey

## Mission
Donkey turns Mozilla's unmodified Firefox into a handheld browser on ROCKNIX. It adds a controller-driven on-screen keyboard (patched wvkbd), InputPlumber profiles and a large-toolbar Firefox profile. It is also the browser that portmart's web apps and Underground Rap Machine open in. Next: keep it working as Firefox and ROCKNIX move, and fix the gaps below.

## State (2026-12-21)
- **Version 0.1.1** on `main`, in sync with `origin/main`. Released as `v0.1.1` on 2026-11-16, with `donkey-aarch64.tar.gz` and its `.sha256`.
- **Distribution:** through portmart (listing `donkey`, Net category). portmart's web apps (Chrome Music Lab, Excalidraw, Webamp) and rap-machine depend on it, so the first of them installed brings Donkey along.
- **Verified** on a Retroid Pocket Flip 2 (ROCKNIX nightly, Sway 1.11): `tools/smoke.sh` passes and the shots are in `build/shots/`. The keyboard, the scale and legibility were confirmed in owner use.
- **Nothing is in flight**, and there have been no commits since 2026-11-15.
- **WebGPU and Chrome-only apps run in Quiote** (`mercurious/quiote`), Donkey's Chrome sibling, not in Donkey.

## Open problems (ranked)
1. **Updates don't reach devices by themselves.** portmart never updates an installed dependency when it installs an app that needs it, so a new Donkey release needs a manual Update on each device. Firefox itself self-updates, or use `install.sh --update-firefox`.
2. **Rap Machine + Gemma** (`URM_AI=1`) has not been tested inside Donkey.
3. **Microphone:** with the mic on auto, a page in Donkey picked the speaker's monitor input instead of the built-in mic. The workaround is to choose the mic once in the page. Donkey sets no default.
4. **GitHub social preview:** not set. `art/banner.png` exists for it, and it can only be uploaded by hand under Settings → Social preview.

## Next steps (ranked)
1. Run Rap Machine + Gemma in Donkey on the Flip 2 and fix whatever breaks.
2. Look into making the device mic the default capture source in the Donkey profile (`app/profile`).
3. Bump `VERSION`, `tools/package.sh`, then publish a GitHub release with the tarball and `.sha256`. The portmart resolver picks it up within 6 h.

## Environment
- **Device:** see AGENTS.md "ROCKNIX" for the ssh alias, the Sway environment, InputPlumber and fonts.
  - `tools/deploy.sh` and `tools/smoke.sh` take `DONKEY_HOST` and `DONKEY_KEY`. The default host is `root@sm8250-12gb.local`.
  - Through portmart, Donkey lives at `/storage/apps/donkey`.
- **Build:**
  - `keyboard/build.sh` needs an aarch64 host with podman. It applies wvkbd `v0.21` plus `keyboard/patches/`.
  - `tools/package.sh` writes `dist/donkey-aarch64.tar.gz`.
  - `node art/render.mjs` (with `VOXEL_GT=<checkout>`) renders the icon and banner.
- **Runtime contract for apps:** `launch.sh` with Firefox arguments, plus `DONKEY_PROFILE`, `DONKEY_CONTROLLER`, `DONKEY_SCALE` and `DONKEY_PREFS` (README "Running apps in Donkey").
  - One session at a time; the pid is in `/run/donkey/firefox.pid`.
  - The keyboard control FIFO is `/run/donkey/keyboard`.
- **Testing:**
  - Scripted input goes through InputPlumber `SendKey`, `SendButtonChord` or `SendEvent`.
  - Take screenshots with `grim`, with the Sway environment set.

## Pointers
- `README.md`: controls, install, the app runtime variables, licensing.
- `AGENTS.md`: the legal lines (never ship Firefox, no Firefox in the name, the keyboard is GPL-3.0) and the device facts.
- `keyboard/README.md`: the wvkbd patches.
- The portmart listing is `catalog/apps/donkey.json` in mercurious/portmart.
