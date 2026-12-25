---
name: runtime-libraries
description: How the Helium binary finds its libraries, icons and settings under Nix. Use when changing package.nix or its wrapper, or when debugging audio, Wayland, screen sharing, GPU, video decoding, GTK dialogs, icons or missing libraries.
---

# Runtime libraries

`package.nix` copies the upstream archive to `$out/opt/helium`, patches it with `autoPatchelfHook` and creates the wrapper `$out/bin/helium`.

## Two kinds of dependencies

- **Linked** (`linkedLibraries`): ELF `NEEDED` entries, see `readelf -d helium`. A missing one fails the build.
- **Loaded with dlopen** (`dlopenLibraries`): invisible to `autoPatchelfHook`. A missing one silently disables a feature. List its soname in `requiredDlopenSonames` so `installCheckPhase` catches it.

| Soname | Package | Without it |
| --- | --- | --- |
| `libpulse.so.0` | `libpulseaudio` | ALSA fallback, wrong stream name, no icon |
| `libpipewire-0.3.so.0` | `pipewire` | No screen sharing on Wayland |
| `libva.so.2`, `libva-drm.so.2` | `libva` | No hardware video |
| `libvulkan.so.1` | `vulkan-loader` | No Vulkan |
| `libGL.so.1`, `libEGL.so.1` | `libglvnd` | No GPU acceleration |
| `libpci.so.3` | `pciutils` | No GPU details |
| `libgtk-3.so.0` | `gtk3` | No GTK dialogs or theme |
| `libXcursor.so.1` | `libxcursor` | X11 cursor theme ignored |
| `libspeechd.so.2` | `speechd-minimal` | No speech synthesis voices |

Left out on purpose: GTK 4 (only with `--gtk-version=4`), Qt 5/6 (optional shims), `libunity`.

## Keep these

- `makeShellWrapper`, not `makeWrapper`: `wrapGAppsHook3` swaps in a binary wrapper that cannot expand `NIXOS_OZONE_WL`.
- The bundled `libvulkan.so.1` is replaced by the Nixpkgs loader, which finds the NixOS drivers.
- GTK 3 GSettings schemas in `XDG_DATA_DIRS`: without them the file chooser aborts.
- Upstream ships only a 256 px icon; smaller sizes are scaled from it.

`tests/audio-stream.nix` checks that the audio stream reports `application.name = "Helium"` and `application.icon_name = "helium"`.

## Host paths

- Profile: `~/.config/net.imput.helium` (`HELIUM_CONFIG_HOME` replaces `~/.config`)
- Policies: `/etc/chromium/policies/managed/*.json`
- Native messaging: `/etc/chromium/native-messaging-hosts`
