**powtools** reads, edits and rebuilds the asset archives of **Punch-Out!! Wii** (Next Level Games, 2009): Python tools plus a Blender add-on that unpack the game's `.dict`/`.data` archives, decode textures, geometry, materials, skeletons, morphs and animations, and write them back.

![Glass Joe before, and the "Iron Joe" example mod after a round trip through the exporter](https://raw.githubusercontent.com/bpijr/powtools/main/docs/img/mod_pipeline/09_result.png)

## Start here

| I want to… | Read |
| --- | --- |
| Install the add-on and set up my dump | [Getting Started](Getting-Started) |
| Reskin or reshape a fighter, step by step with screenshots | [Make a Mod](Make-a-Mod) |
| Load my mod in Dolphin without rebuilding the ISO | [Testing in Dolphin](Testing-in-Dolphin) |
| Figure out why something looks wrong or hangs in game | [Troubleshooting](Troubleshooting) |
| Understand the file format itself | [File Format](File-Format) and the rest of the **Reference** pages in the sidebar |

## What works

| Capability | Evidence | Limit |
| --- | --- | --- |
| Unmodified `.dict`/`.data` rebuild | Byte-identical across 1,194 retail archives, including 260 NIS containers | Only bounded, proven mutations are offered |
| Geometry, textures and materials | Proven layouts, topology/texture patches, guarded material inputs and Blender round-trips | New mesh/node slots and unproven shader fields remain locked |
| Fighter animation | Decoder, encoder and Blender import/export | Engine timing and IK remain unestablished |
| Cinematics (experimental) | Strict directory ownership, bounded camera samples, Blender cutscene round-trip | Lens, timing, bindings and runtime framing untested |
| Behavior and effects (experimental) | Readable graphs with narrow float/texture-hash editors | Scripts, particle placement and most fields remain opaque |
| New selectable roster slot | Not implemented | Requires work outside the archive pipeline |

This is research software. Work on copies, keep the original archives beside every mod, and
validate output before loading it in Dolphin or on hardware. **No game files are included**; you
need your own dump. Executable addresses in these pages refer to PAL `R7PP01`, revision 0.

## Credits

Created by Bryan Intindola. HiddenBoi's earlier community research and documentation informed this
work. Switch-Toolbox's open NLG readers provided important comparative format information.
RoadrunnerWMC is credited for the NLG name-hash algorithm noted in `nlg_hash.py`.

Punch-Out!!, Wii and Nintendo are trademarks of their respective owners. This is an unofficial
project and is not affiliated with or endorsed by Nintendo or Next Level Games.
