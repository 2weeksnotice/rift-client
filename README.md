# Rift

**Rift Client** is a performance-first client for Minecraft: Java Edition 26.3, built on Fabric,
with built-in developer inspection tools. **Rift Launcher** is its desktop launcher: a
Prism-style instance manager with Rift's look.

> Rift is an independent project. It is not affiliated with or endorsed by Mojang Studios or
> Microsoft. The source code is not public yet; this page describes the project.

## Rift Launcher

- Instances with their own Minecraft version, Fabric loader, mods, Java and memory settings
- Optional Rift add-on packs (performance, shaders, building tools). Mods are downloaded from
  Modrinth at install time and checked against pinned SHA-512 hashes; nothing is bundled or
  redistributed
- Mod management, Java detection, and read-only import of existing Prism Launcher instances

### Sign-in and account security

- Sign-in uses Microsoft's device-code flow with the player's own Microsoft account.
- Before the game launches, Rift checks game ownership through the Minecraft services API.
  It does not offer offline accounts and does not bypass authentication, ownership or license
  checks.
- Sign-in tokens are stored only in the operating system's credential store (macOS Keychain,
  Windows Credential Manager), never in plain files, and are never sent anywhere except
  Microsoft, Xbox Live and Minecraft services.
- No telemetry.

## Rift Client

- Curated, pinned optimization mods (Sodium, Lithium, FerriteCore and others), downloaded from
  their official sources
- Developer tools: read-only packet inspector, progression and performance views
- A redesigned in-game interface

Gameplay and protocol behaviour are not altered, and Rift contains no cheats, exploits or
anti-cheat evasion.

## Status

In active development. Rift Launcher creates instances and installs mods today. Microsoft
sign-in and launching are being added.

## Contact

Questions about Rift can be raised in this repository's issues.
