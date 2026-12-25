---
name: usage
description: How users consume helium-nix. Use for any question or change about installation, flake outputs, the NixOS or Home Manager module, the overlay, command-line flags, enterprise policies or the README.
---

# Usage

## Flake outputs

```text
packages.<system>.{default,helium}
apps.<system>.{default,helium}
checks.<system>.{helium,release-metadata,audio-stream,modules,formatting}
legacyPackages.<system>.helium
devShells.<system>.default
formatter.<system>
overlays.default
nixosModules.{default,helium}
homeModules.{default,helium}      # homeManagerModules is an alias
```

## Module options (`programs.helium`)

| Option | NixOS | Home Manager |
| --- | --- | --- |
| `enable`, `package`, `commandLineArgs` | yes | yes |
| `policies` | yes | no |

- Chromium-based browsers read policies only from `/etc` on Linux, so only the NixOS module can set them. It writes `/etc/chromium/policies/managed/helium.json`.
- That directory is shared: these policies also apply to Chromium, and `programs.chromium` policies also apply to Helium.
- A custom `package` must support `.override { commandLineArgs = ...; }`.

## Without a module

```nix
inputs.helium-nix.packages.${pkgs.stdenv.hostPlatform.system}.helium.override {
  commandLineArgs = [ "--force-dark-mode" ];
}
```

## Host settings

- `NIXOS_OZONE_WL=1` enables native Wayland.
- `services.pipewire.pulse.enable = true` lets mixers show Helium's own name and icon.

When an option or output changes, update the module, `tests/modules.nix`, this skill and `README.md` together.
