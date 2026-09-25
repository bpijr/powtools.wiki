## What you need

- **Your own dump** of Punch-Out!! Wii. Extract the disc so you have the `files/art/` tree; the
  fighters are in `art/characters/<name>.dict` + `.data`, and `art/hashid.bin` is the name registry.
- **Blender 3.0 or newer.** Import/export round-trips are tested on 3.6 and 5.2.
- **Python 3.10+** for the command-line tools and the validator.
- **Dolphin** with Riivolution support to try mods in game ([Testing in Dolphin](Testing-in-Dolphin)).

## Get the tools

Download or clone [the repository](https://github.com/bpijr/powtools) and keep the folder together. Put your game's `art/`
files in the repo's `art/` folder, or anywhere else; the tools only need the path.

```text
potools/
  formats/   pure-Python codecs (no Blender needed)
  blender/   the Blender add-on
  tools/     command-line tools: validate_mod, nlg_unpack, dol_tool, nlg_dol
  tests/     unit tests and headless Blender round-trips
docs/        the source of these wiki pages
```

## Install the Blender add-on

1. Blender ▸ Edit ▸ Preferences ▸ Add-ons ▸ Install… ▸ pick **only**
   `potools/blender/po_tools_bootstrap.py`, then tick it (1). It loads the rest in place from the
   repository folder.
2. If it can't find the tools, set its **potools folder** preference (2) or the `PO_POTOOLS`
   environment variable. The panel underneath says which folder it loaded from; **Reload PO Tools**
   picks up changes without restarting Blender.

![Add-on preferences](https://raw.githubusercontent.com/bpijr/powtools/main/docs/img/mod_pipeline/01_addon.png)

You'll then have **File ▸ Import / Export ▸ Punch-Out!! Asset (.dict)** and a **PO Tools** tab in
the 3D view sidebar (press N).

## Three rules that save you trouble

1. **Keep the extracted folder intact.** The importer finds `hashid.bin` by walking up from the
   `.dict` you open. Without it, bone and mesh names can't be resolved.
2. **Export outside the repository.** The exporter refuses to write game files inside the Git
   checkout (so nobody commits Nintendo's data by accident), and it never overwrites an existing
   export. Use something like `D:\po_mods\mymod\` and a fresh name per attempt.
3. **Validate before you boot.** A boot tells you "froze or didn't"; the validator tells you which
   structural rule broke, in about a second:

```bash
python potools/tools/validate_mod.py D:/po_mods/mymod/glassjoe.dict art/characters/glassjoe.dict
```

## Command line

From the repository root:

```bash
python potools/tools/nlg_unpack.py art/characters/glassjoe.dict
python potools/formats/nlg_material.py list art/characters/glassjoe.dict
python potools/tools/validate_mod.py path/to/mod/glassjoe.dict art/characters/glassjoe.dict
```

The repacker reads and writes `.dict` and `.data`. It does **not** regenerate `.debug`, and the game
doesn't need it for mods.

## Run the tests

```bash
python -m unittest discover -s potools/tests
blender --background --factory-startup --python-exit-code 1 --python potools/tests/blender/blender_fighter_roundtrip.py
```

Unit tests use synthetic archives. Set `PO_FIXTURE_ROOT` to your dump's `art` folder to also run
the dump-backed cases.

Next: [Make a Mod](Make-a-Mod).
