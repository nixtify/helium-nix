---
name: validate
description: Check, build and test helium-nix. Use after every file change, before every commit, and when CI fails.
---

# Validate

```bash
nix fmt
nix flake show --no-write-lock-file
nix flake check --no-write-lock-file --print-build-logs
nix build .#helium --no-write-lock-file --print-build-logs
./result/bin/helium --version
```

- `nix flake check` covers formatting, modules, release metadata and the audio stream test.
- Git-track new files first, otherwise the flake does not see them.
- `flake.lock` must stay unchanged unless the task is a dependency update.
- For documentation-only changes, `nix flake show` is enough.
- CI builds on both architectures. Report which one you did not test locally.
