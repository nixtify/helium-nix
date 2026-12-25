# Helium, the Nix way

[Helium](https://github.com/imputnet/helium-linux) is a private, Chromium-based browser. This flake takes the official signed Linux build and makes it feel native on NixOS and on any distribution with Nix.

**Try it now, install nothing:**

```bash
nix run github:nixtify/helium-nix
```

[![CI](https://github.com/nixtify/helium-nix/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nixtify/helium-nix/actions/workflows/ci.yml) · `x86_64-linux` · `aarch64-linux`

## Why this flake

- **Verified.** Every release is checked against Helium's signing key before its hash is pinned.
- **Always fresh.** A daily job looks for new releases and publishes them only after they build and start.
- **Everything works.** PipeWire audio, Wayland screen sharing, VA-API video and Vulkan are wired up.
- **Declarative.** Flags and browser policies live in your NixOS configuration.

## Install

Pick the one that matches your setup.

<details open>
<summary><b>NixOS</b></summary>

Add the input to your `flake.nix`:

```nix
inputs.helium-nix.url = "github:nixtify/helium-nix";
```

Then enable the module in your system configuration:

```nix
{ inputs, ... }:
{
  imports = [ inputs.helium-nix.nixosModules.default ];

  programs.helium.enable = true;
}
```

`inputs` has to reach your modules through `specialArgs = { inherit inputs; };`.

</details>

<details>
<summary><b>Home Manager</b></summary>

Add the same input, then:

```nix
{ inputs, ... }:
{
  imports = [ inputs.helium-nix.homeModules.default ];

  programs.helium.enable = true;
}
```

`inputs` has to reach your modules through `extraSpecialArgs = { inherit inputs; };`.

</details>

<details>
<summary><b>Any distribution with Nix</b></summary>

```bash
nix profile add github:nixtify/helium-nix
```

Update later with:

```bash
nix profile upgrade helium-nix --refresh
```

</details>

## Make it yours

```nix
programs.helium = {
  enable = true;
  commandLineArgs = [ "--force-dark-mode" ];
  policies.PasswordManagerEnabled = false; # NixOS module only
};

# Native Wayland for Chromium-based browsers
environment.sessionVariables.NIXOS_OZONE_WL = "1"; # NixOS
```

Policies use Chromium's shared directory, so they also apply to Chromium on the same machine.

## One set of libraries

The modules use the Nixpkgs of your own configuration, so libraries are shared with the rest of your system instead of being installed a second time. `nix run` and `nix profile` use the tested revision from this repository.

If your Nixpkgs ever causes trouble, switch back to the tested build:

```nix
programs.helium.package = inputs.helium-nix.packages.${pkgs.stdenv.hostPlatform.system}.helium;
```

---

<sub>Packaging code: GPL-3.0-only. Independent project, not affiliated with Helium. Details in <a href="NOTICE.md">NOTICE.md</a>.</sub>
