# Interoperability scope

foxhound is an unofficial compatibility layer for the supported Xbox Series
title. This page describes how it stays within interoperability practices. It
is a technical summary, not legal advice. See [COMPLIANCE.md](COMPLIANCE.md)
for scope and distribution rules.

## How it works

- The layer reimplements the console APIs the title imports at a high level
  (`crates/victory-hle`) so the title's own x86-64 code runs natively.
- It translates the title's GPU work and shaders to host Direct3D 12.
- It reads the user's own copy from outside the repository and writes derived
  data to the user's cache and data folders.
- Compatibility patches and hooks are applied to a derived copy of the user's
  executable, identified by build and guarded by byte signatures. The derived
  copy lives in the user's cache folder, outside the repository. The project
  does not distribute patched binaries or modify the user's original file.
- The network layer answers online console APIs as an offline console and
  keeps outbound connections to loopback. It is a compatibility shim, not a
  general-purpose sandbox.

## What is distributed

- Source code for the layer and its tooling under GPL-3.0-or-later.
- Original build, test, diagnostic and documentation files.
- Build identities, per-build offsets and byte-pattern signatures used to
  recognize the user's own executable.
- The BCPack constant tables described below.

## What is not distributed

- The title, its executable, code, assets, art, audio, video, fonts, data or
  archives.
- Dumps, decryption keys, extracted tables, shader dumps, decompiled or
  disassembled code, saves, accounts or tokens.
- Installers, repacks, links to game files, or help obtaining a copy.
- NVIDIA Streamline, DLSS or other vendor components.

The user must obtain the title lawfully and supply their own copy. The project
does not provide, link to or help obtain one.

## Asset policy

Nothing from the game is stored in this repository. The allowlist is enforced
by `cargo xtask policy` and documented in [asset-policy.md](asset-policy.md).

The one exception is `crates/victory-formats/src/bcpack-tables.bin` (about
78 KB), the constant tables needed to decode the BCPack format. They cannot be
derived, ship by the owner's decision and are not covered by the project's
licence.

## Vendor components

Optional DLSS features load NVIDIA Streamline/DLSS files that the user obtains
from NVIDIA under NVIDIA's licence. They are not part of this repository and
are not GPL. The layer loads them from `VICTORY_STREAMLINE_DIR`; it does not
mirror, bundle or bypass their checks. See [dlss.md](dlss.md).

## Licensing and attribution

The project keeps the history and attribution of VIctory and the forks named
in [README.md](../README.md). Upstream notices and licences remain in effect.
The BCPack tables are the documented exception; vendor components remain under
their vendors' licences.

## Limits

- Online play, accounts, purchases and game servers are not provided.
- The console profile the layer presents (Series X or Series S) is local
  compatibility metadata, not a real console, credential or attestation.
- Compatibility is a work in progress and is not guaranteed.
- The project is provided "as is" and this page is not legal advice.
