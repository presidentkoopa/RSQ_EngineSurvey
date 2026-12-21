# Check of 15_SURFACE.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it. The game was run once, on the rig's engine, on the owner's `doom2.wad`, for the keys.

**Citations:** all 16 opened. One moved. **Result: 16 OK.** With so few, the sample was drawn from the two lists instead.

**Sample of the settings list:** seed `11515`, 20 of 777. For each: defined where the list says, saved or not as listed, and in a menu or not. **20 OK.**
**Sample of the functions list:** seed `11515`, 20 of 715. For each: declared in the engine's scripts, and its callers searched again by hand. **20 OK.**

## What was run

`bind w; bind a; bind shift; bind ctrl; bind uparrow; bind mouse1; bind j` on a fresh settings folder, with a test mod whose `DEFBINDS` sets J. Printed: W, A, Ctrl, Up and J empty; Shift `+oh_attack`; Mouse1 `+attack`.

## What I tried to break

- **My own cut line AE.** Report 10 said no caller was found *in the engine* for `SpawnGpuParticles`, and it went on the "easy, nothing can be using it" list. RS_Ballistics calls it in four places (`zscript/rsb/impact.zs`, three; `zscript/rsb/bullet.zs`, one). **Wrong list.** Report 10 and the cut list are corrected. The test switch beside it can still go.
- **The first count of functions.** Its total was right and its contents were not: six missing, six that no script can call. Counted again from the scripts themselves.
- **"RS_Avatar uses `GetModelBoundsHint`."** The first search said four times. All four are in its `reference/retired_holsters` folder. Retired folders were then left out, and report 14 stands.
- **"Read by nothing."** 20 settings looked unread. 15 are read another way: by a name built while running (`ext_haptic_level_*`), as a flag, or in the setting's own code. Five are left, and three of those are Selaco's.
- **"No menu row is dead."** Five rows name something that is not a REMA setting: three colour sliders for the player, and two older rows that stock has as well. None is REMA's.
- **Hidden settings.** The twelve recommended for a menu were searched again by hand in every menu file and in the three mods.
- **Name matching has a limit.** A function with a common name (`Get`, `Set`, `Hold`, `Remove`) can look used because something else has that name. So "in use" is weaker than "no caller found" in this list.
