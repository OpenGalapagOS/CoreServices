# AGENTS.md

Guidance for working in this repository.

## Rules

The rules are those of GalapagOS and of DSX. Read both first, all of them:

- [`AGENTS.md` on the `develop` branch of `OpenGalapagOS/GalapagOS`](https://github.com/OpenGalapagOS/GalapagOS/blob/develop/AGENTS.md)
- [`AGENTS.md` on the `develop` branch of `thisisthepy/desktop-subsystem-for-everything`](https://github.com/thisisthepy/desktop-subsystem-for-everything/blob/develop/AGENTS.md)

The requirements (`O-FR-*`, `O-NFR-*`), the decisions, the plan and its stages (`G*`) are in GalapagOS's
documents. This file has only what is different here.

## Branches

`main` and `develop`, and no others that stay. Work happens on `develop`, and `main` gets it through a
pull request.

## What to know before a change

- Stage G7, and G6 for IOKit. O-FR-9 is the requirement.
- **No source of Apple's goes in this repository.** It is fetched at the version GalapagOS pins. None of
  the four is in `systems/versions.toml` yet: add it there first, from Apple's list for the same release.
- **A patch to a file under the Apple Public Source License 2.0 is under that licence** and says so in its
  first lines. Our own files are Apache-2.0.
- **A wrong certificate is refused.** A check that is not written yet fails; it never answers that all is
  well.
- **ravynOS's CoreServices names no licence.** Do not copy from it.
- **Versions are pinned in GalapagOS** (`systems/versions.toml`), those of the sources and that of this
  repository. Nothing is pinned here.
- **Fetched sources and build outputs stay out of git**, in `.scratch/` and `build/`.
- **What belongs here and what does not** is in the README, under "Where it ends". A change that moves
  that line is made in GalapagOS's documents first.
