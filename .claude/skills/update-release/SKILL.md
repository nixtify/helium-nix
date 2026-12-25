---
name: update-release
description: Update Helium to a new upstream release or refresh nixpkgs. Use for anything about versions, hashes, release signatures, version.nix, scripts/update.py or the update workflows.
---

# Update the release

Needs Nix and GnuPG (`nix develop` provides GnuPG and Python).

```bash
python3 scripts/update.py --check   # report only
python3 scripts/update.py           # verify and pin the latest release
python3 scripts/update.py --force   # verify and hash the current release again
```

Then follow the `validate` skill.

## Rules

- `scripts/update.py` is the only writer of `version.nix`. Never edit hashes by hand.
- Both tarballs and both detached signatures must exist and verify against `upstream/helium-signing-key.asc`.
- If upstream rotates its key, stop. Confirm the new fingerprint with an official source, then change the key file, `EXPECTED_FINGERPRINT` and `NOTICE.md` together.

## Automation

- `update-upstream.yml` runs daily at 01:47 UTC, changes only `version.nix`, and pushes to `main` after all checks pass.
- `update-nixpkgs.yml` runs daily at 03:17 UTC and changes only `flake.lock`.
- Both can be started manually and stop if `main` moved during validation.
- CI re-verifies the metadata against the latest release, so it fails when a newer Helium exists. The fix is an update, not a change to CI.
