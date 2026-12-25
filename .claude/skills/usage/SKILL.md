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

## Which Nixpkgs is used

- **Modules and overlay:** the Nixpkgs of the user's configuration, so libraries are shared with the system. No `inputs.nixpkgs.follows` is needed for that.
- **`nix run`, `nix profile` and `packages.*`:** the revision in this repository's `flake.lock`, which CI tests.
- **Fallback:** set `programs.helium.package` to the matching `packages.<system>` output to use the locked revision in a module. Nix does not switch over by itself when a build fails.

Never let a module default point to `self.packages`: that brings back a second copy of every library. `tests/modules.nix` guards this.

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
