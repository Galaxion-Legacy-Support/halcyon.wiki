# Scripting

Halcyon runs scripts written in **LSL**, the Linden Scripting Language that Second Life uses. Scripts made for Second Life mostly work unchanged; the gaps are listed in [LSL Function Support](LSL-Function-Support).

## The script engine: Phlox

Halcyon's script engine is **Phlox**, written by InWorldz. It compiles LSL to its own bytecode and runs every script in the region on a shared scheduler, so a busy script can't stall the others. A script's state (its variables and where it was) is kept when the region restarts and travels with the object across regions.

Phlox lives in its own repository ([HalcyonGrid/phlox](https://github.com/HalcyonGrid/phlox)). The region server's side, which carries out each function, is in `InWorldz/InWorldz.Phlox.Engine`.

## What's supported

| | |
| --- | --- |
| Second Life's LSL functions | 371 of 525 work. 12 more exist but do nothing yet, and 122 are missing. See [LSL Function Support](LSL-Function-Support). |
| Second Life's events | 35 of 43. The missing ones belong to features Halcyon doesn't have yet, such as combat, pathfinding and Experiences. |
| Halcyon's own functions | 134: 81 `iw` functions and 53 `bot` functions. See [Halcyon Script Functions](Halcyon-Script-Functions). |

The missing functions are grouped by feature in the issue tracker, under the `LSL compatibility` label. The simplest group to start on is [#110](https://github.com/Galaxion-Legacy-Support/halcyon/issues/110), new text, list and hashing functions, which need no changes outside the script engine.

## Differences from Second Life

Some known differences, each tracked as an issue:

- Scripts and notecards can be saved with Windows line endings on Windows servers, which changes how multi-line strings behave ([#18](https://github.com/Galaxion-Legacy-Support/halcyon/issues/18), [#20](https://github.com/Galaxion-Legacy-Support/halcyon/issues/20)).
- A script set to not running can start again after shift-copying or a region restart ([#54](https://github.com/Galaxion-Legacy-Support/halcyon/issues/54)).
- Halcyon's `iw` functions are InWorldz's names. Renaming them to `hal`, keeping the old names working, is proposed in [#29](https://github.com/Galaxion-Legacy-Support/halcyon/issues/29).

All script bugs carry the `area: scripts` label.

## Lua scripting (SLua)

Second Life has added a second scripting language, SLua, based on Luau (a typed version of Lua). Halcyon doesn't support it. What supporting it would take is set out in [#126](https://github.com/Galaxion-Legacy-Support/halcyon/issues/126); it is not yet on our [Roadmap](Roadmap).
