# helium-nix

Nix flake that packages the official signed Helium Browser Linux tarballs (`x86_64-linux`, `aarch64-linux`). Nothing is built from source.

## Skills (mandatory)

Before you start a task, match it against this table and load every skill that applies, without being asked. If the topic changes, load the matching skill then.

| Topic | Skill |
| --- | --- |
| Installation, flake outputs, modules, overlay, flags, policies, README | `usage` |
| New Helium version, hashes, signatures, `version.nix`, update workflows | `update-release` |
| `package.nix`, wrapper, libraries, audio, Wayland, GPU, icons, runtime errors | `runtime-libraries` |
| Any file change, before committing, and any CI failure | `validate` |

## Layout

- `package.nix`: the package and its wrapper
- `version.nix`: version and hashes, written only by `scripts/update.py`
- `modules/`: NixOS and Home Manager modules
- `tests/`: flake checks
- `upstream/`: pinned Helium signing key

## Rules

- Write everything in this repository in English: code, comments, docs, commit messages.
- Never commit secrets, personal data, private host names or local paths.
- Never bypass signature or hash verification.
- Keep this file short. Put commands and longer explanations into a skill, and add new skills to the table.
