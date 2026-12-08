# 18 — Sound and music a mod can drive

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag.

**The question:** on a stock QZD 17.3 install, with only SNDINFO, SNDSEQ, REVERBS, MAPINFO, MUSINFO,
ZScript, DECORATE, ACS and sound files, what can a mod do with sound and music? Where is the listener in
VR? What happens at the channel limit? What is impossible without an engine change?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it;
the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims (what a branch does, what order things happen in) are source reading, not listening tests.

**Three source trees are cited.** A path with no prefix is the engine repo. The prefix `QuestZDoom:`
marks the wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3`: the Quest launcher, the native
VR layer, the makefiles of every support library and the full OpenAL source the Quest build compiles. The
prefix `ZMusic:` marks the music library `github.com/emawind84/ZMusic` at the commit the wrapper pins
(9f264e99). The Quest build links `openal` and `zmusic` as shared libraries (`mobile/Android_src.mk:635`),
built from those two trees (`QuestZDoom:Projects/Android/jni/Android.mk:6`, `:11`). What they contain is
set out in §7.6 and §11.5.

**Two support libraries are readable only through their build files.** `libsndfile-android` and
`fluidsynth-lite` are on the build's include list (`QuestZDoom:Projects/Android/jni/Android.mk:5`, `:8`). Their
makefiles and libsndfile's `config.h` are in the checkout; their `.c` files are not. What the build files
show for OGG, FLAC and WAV is in §11.5.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Define sounds, aliases, random lists in SNDINFO | EXISTS | S | §3, §4 |
| 2 | Per-sound volume, attenuation, rolloff curve, fixed or ranged pitch | EXISTS | S | §4 |
| 3 | Random pitch from `$pitchshift` | EXISTS, but only if the player turns `snd_pitched` on (default off) | S | §4.4 |
| 4 | Limit copies of one sound (`$limit`), one-at-a-time sounds (`$singular`) | EXISTS; default limit is **2 copies within 256 units** | S | §4.3 |
| 5 | Play a sound on an actor with slot, flags, volume, attenuation, pitch, start offset | EXISTS (`A_StartSound`) | S | §5 |
| 6 | Change volume or pitch of a playing actor sound | EXISTS (`A_SoundVolume`, `A_SoundPitch`) | S | §5 |
| 7 | Play a sound at a world point with no actor | EXISTS (`S_StartSoundAt`); cannot be moved or stopped one by one | S | §5.4 |
| 8 | Play an unpositioned (2D) sound | EXISTS (`S_StartSound`); **never cut by channel, cannot be stopped one by one** (one side door for slot `CHAN_VOICE`, HACK, not run) | S | §5.4 |
| 9 | Ask whether an actor is playing a sound | EXISTS (`IsActorPlayingSound`) | S | §5 |
| 10 | Read sound length | EXISTS (`S_GetLength`) | S (loads the sound) | §5 |
| 11 | Read playback position of a playing sound | **WALL** | — | Walls |
| 12 | 3D positioning with distance rolloff | EXISTS | S | §7 |
| 13 | Doppler | **WALL** (doppler factor forced to 0) | — | §7 |
| 14 | Listener follows the head pose (position, pitch, roll) in VR | **WALL**: listener is the camera actor's origin and yaw | — | §8 |
| 15 | Sound from a sector (area sound) or a polyobject | EXISTS through sound sequences only | S | §9 |
| 16 | Scripted sound sequences (SNDSEQ) on actors, sectors, polyobjects | EXISTS | S | §9 |
| 17 | Ambient sound things (`$ambient`) | EXISTS | S | §4.6 |
| 18 | Reverb per map zone, switched at runtime | EXISTS, but only if the player turns `snd_efx` on (default off). The Quest OpenAL build has EFX reverb (§7.6) | M (not measured) | §10 |
| 19 | Underwater muffling | Pitch drop always; low-pass only with EFX | S | §10 |
| 20 | Per-sound DSP (filter, echo, distortion on one sound) | **WALL** | — | Walls |
| 21 | Change music from script, with sub-song and loop flag | EXISTS (`S_ChangeMusic`) | S-M (depends on format) | §11 |
| 22 | Music volume from script | EXISTS (`SetMusicVolume`, 0 to 2); not saved | S | §11 |
| 23 | Crossfade between two songs, or two songs at once | **WALL** (one song handle); HACK with looped sounds | — | §11.4 |
| 24 | Seek in music, read music position, sync to the beat | **WALL** | — | Walls |
| 25 | Per-map music, intermission music, per-song volume and MIDI device | EXISTS | S | §11, §12 |
| 26 | Player sounds per class, gender and skin | EXISTS | S | §4.7 |
| 27 | Offhand weapon sound on its own slot | EXISTS (automatic, `CHAN_OFFWEAPON` = slot 5) | S | §6 |
| 28 | Voice lines (dialogue) | EXISTS for Strife-style dialogue; otherwise just sounds | S | §12 |
| 29 | Runtime-generated audio (synthesis, streaming from script) | **WALL** | — | Walls |
| 30 | Haptics driven by audio | **WALL** (no link between the sound code and haptics) | — | Walls |
| 31 | Stereo sound effects on Quest | **WALL** for every file that goes through the decoder (mixed to mono at load). **HACK, not run:** a stereo Creative VOC file skips that code | — | §7.4 |
| 32 | Stop every sound | EXISTS (`System.StopAllSounds`) | S | §5.4 |
| 33 | Binaural (HRTF) output on Quest | **WALL** on a stock install: the Quest OpenAL lacks the extension the engine uses, and its own HRTF switch is a config file nothing ships | — | §7.3, §7.6 |
| 34 | MIDI and MUS music on Quest | EXISTS: FluidSynth with the bundled `qzdoom.sf2` | M (software synth, not measured) | §11.5 |
| 35 | MP3, module and game-console music on Quest | EXISTS (mpg123, libxmp/DUMB, game-music-emu are compiled in) | S-M | §11.5 |
| 36 | OGG Vorbis, FLAC and WAV music or sound effects on Quest | EXISTS by the build files: libsndfile 1.0.25 is built with its WAV, FLAC and Ogg Vorbis sources and the external-libraries switch on. Its `.c` files were not read and nothing was played. No Opus source is in the build | S-M | §11.5 |

---

## 1. Eight facts that shape all sound work

1. **A sound slot ("channel") is per source, not global.** Starting a sound on slot N of an actor stops what
   that actor was playing on slot N, and nothing else (`src/common/audio/sound/s_sound.cpp:545-562`).
   `CHAN_AUTO` and `CHANF_OVERLAP` skip that stop (`s_sound.cpp:537-542`, `:545`).
2. **By default only two copies of one sound play near each other.** A new definition gets `NearLimit` 2
   (`src/common/audio/sound/s_soundinternal.h:400`) and a limit range of 256 units (`s_soundinternal.h:88`).
   The third copy is dropped without a message (`s_sound.cpp:504-515`). Raise it with `$limit` (§4.3).
3. **Volume never goes above 1.** The caller's volume times the SNDINFO `$volume` is clamped to 1
   (`s_sound.cpp:438`), and the OpenAL source's maximum gain is the effects volume
   (`src/common/audio/sound/oalsound.cpp:1473-1474`). To make one sound louder, make the others quieter.
4. **The listener is the console player's camera actor: its origin and its yaw.** No head position, no
   pitch, no roll (`src/sound/s_doomsound.cpp:778-785`, `oalsound.cpp:1754-1763`). See §8.
5. **Two player switches gate features.** Random `$pitchshift` needs `snd_pitched`
   (`s_sound.cpp:53`, `:391`). Reverb needs `snd_efx` (`oalsound.cpp:61`, `:768`). Both default off.
6. **On Quest every decoded sound effect becomes mono.** The mobile build forces a mono downmix in
   `LoadSound` (`oalsound.cpp:1107-1108`, `:1175-1176`). Music is a separate stream and is not touched by
   this code. Creative VOC files do not pass through `LoadSound` either (§7.4).
7. **There is one music handle.** `S_ChangeMusic` stops the old song before it opens the new one
   (`src/common/audio/music/music.cpp:753`). No crossfade, no layering (§11.4).
8. **Sound is presentation, not game state.** Starting a sound never changes the playsim. Sounds on other
   levels than the one being shown are dropped (`s_doomsound.cpp:480-482`). Random sound picks and random
   pitch use client-side random generators (`s_doomsound.cpp:1190`, `s_sound.cpp:64`).

---

## 2. The full surface

### 2.1 SNDINFO commands

**How this list was made:** the string table `SICommandStrings` at `src/sound/s_advsound.cpp:211-241` holds
every `$` word the parser matches. Each was looked up in the `switch` at `s_advsound.cpp:678-1139`.
Re-run: `grep -n '"\$' src/sound/s_advsound.cpp` and `grep -n 'case SI_' src/sound/s_advsound.cpp`.

| Command | Syntax (from the parser comment or code) | Parser | What it sets |
|---|---|---|---|
| (none) | `logicalname lumpname` or `logicalname = lumpname` | `s_advsound.cpp:1141-1155` | Maps a name to a lump. The first mapping in a lump decides whether `=` is required in the rest of that lump (`:1144-1151`). |
| `$ambient` | `<num> <name> [point [atten] \| surround \| world] <continuous \| random <min> <max> \| periodic <secs>> <volume>` | `:680-769` | Ambient slot for `AmbientSound` things (§4.6). |
| `$random` | `<name> { <name> ... }` | `:1007-1036` | Random list. A list of one becomes an alias (`:1026-1031`). |
| `$playersound` | `<class> <gender> <name> <lump>` | `:794-807` | Player sound. Lump `dsempty` marks it silent (`:801-804`). |
| `$playersounddup` | `<class> <gender> <name> <target player sound>` | `:809-824` | Copy of another player sound. Target must be a player sound (`:818-821`). |
| `$playercompat` | `<class> <gender> <name> <compat name>` | `:826-840` | Old non-`*` name that links to a player sound. |
| `$playeralias` | `<class> <gender> <name> <existing sound name>` | `:842-852` | Player sound that points at a normal sound. |
| `$alias` | `<alias> <real name>` | `:854-869` | Alias. Uses the target's limit (`:866`). |
| `$limit` | `<name> <max copies> [<distance>]` | `:871-885` | `NearLimit` clamped 0..255, optional range (stored squared). |
| `$singular` | `<name>` | `:887-896` | Only one copy at a time, anywhere. |
| `$pitchshift` | `<name> <0..7>` | `:898-908` | Random pitch mask `(1<<n)-1`. |
| `$pitchshiftrange` | `<0..7>` | `:930-934` | Default pitch mask for sounds defined **after** this line. |
| `$pitchset` | `<name> <pitch> [<max pitch>]` | `:910-928` | Fixed pitch, or a random range. |
| `$volume` | `<name> <volume>` | `:936-946` | Multiplier on the caller's volume. |
| `$attenuation` | `<name> <factor>` | `:948-958` | Multiplier on the caller's attenuation. |
| `$rolloff` | `*\|<name> [linear\|log\|custom] <min> <max or factor>` | `:960-1005` | Distance curve. `*` sets the global default (`:968-972`). |
| `$musicvolume` | `<music> <factor>` or `<music> <N>db` | `:1038-1051` | Per-song volume. |
| `$musicalias` | `<name> <real music>` | `:1053-1079` | Music name redirect. Target `none` means "ignore this song" (`s_doomsound.cpp:166-171`). |
| `$mididevice` | `<music> <device> [, <args>]` | `:1081-1117` | Forces a MIDI synth for one song. Devices: `timidity`, `fmod`/`sndsys`, `standard`, `opl`, `default`, `fluidsynth`, `gus`, `wildmidi`, `adl`, `opn` (`:1089-1099`). |
| `$modplayer` | `<music> <XMP\|libXMP\|dumb\|libdumb>` | `:1119-1131` | Forces a module player for one song. |
| `$map` | `<mapnum> <music>` | `:771-783` | Hexen-style default music by level number (used at `src/gamedata/g_mapinfo.cpp:2239-2244`). |
| `$ifdoom` `$ifheretic` `$ifhexen` `$ifstrife` | block until `$endif` | `:1133-1138`, `:667-674` | Skips to `$endif` when the game does not match. `$ifdoom` also matches Chex (comment at `:1133`). There is no `$else` and no nesting counter. |
| `$endif` | | `:669` | Only read while skipping. |
| `$registered` `$edfoverride` | | `:785-788` | Accepted, do nothing. |
| `$archivepath` | `<string>` | `:790-792` | Reads one string, unused. |
| `$replaygain` | | in the table at `:228`, **no `case`** in `:678-1139` | The word is matched and then nothing consumes its arguments. By code reading they are then parsed as a `name lump` mapping. Do not use it. |

A `$` word that is not in the table has no `case` either, so its arguments are also read as a sound
mapping. Check spelling.

**Which lumps are read.** Every lump named `SNDINFO` in the global namespace, in load order
(`s_advsound.cpp:599-608`). A map can add one more with MAPINFO `sndinfo`/`soundinfo`
(`g_mapinfo.cpp:1401-1412`); when the map's value changes, all sounds are unloaded and the global lumps are
parsed again, then the local one (`s_doomsound.cpp:289-301`).

**Where the lump name is looked up.** `S_AddSound` resolves the lump as a full path first, then as a short
name in the `sounds/` namespace (`s_advsound.cpp:419`; the namespace is the `sounds/` folder,
`src/common/filesystem/source/filesystem.cpp:145`).

### 2.2 Per-sound data (what the commands write)

From `struct sfxinfo_t`, `s_soundinternal.h:76-113`:

| Field | Default | Line | Written by |
|---|---|---|---|
| `Volume` | 1 | `:85` | `$volume` |
| `LimitRange` | 256*256 | `:88` | `$limit` |
| `DefPitch`, `DefPitchMax` | 0, 0 | `:89-90` | `$pitchset` |
| `NearLimit` | 4 in the struct, **2** for every sound made through `AddSoundLump`/`FindSoundTentative` (`:400-401`) | `:92` | `$limit` |
| `PitchMask` | 0 | `:94` | `$pitchshift`, `$pitchshiftrange` |
| `bSingular` | false | `:99` | `$singular` |
| `Attenuation` | 1 | `:106` | `$attenuation` |
| `link` | none | `:108` | `$alias`, `$random`, player sounds |
| `Rolloff` | zero, meaning "use the global one" (`s_sound.cpp:485-488`) | `:112` | `$rolloff` |

### 2.3 ZScript: every sound and music function

**How this list was made:** `grep -rn -i 'sound\|music\|sndseq\|reverb\|environment' --include=*.zs
wadsrc/static/zscript | grep -i 'native\|deprecated'`, with the per-game monster files dropped, then each
name was matched to its `DEFINE_ACTION_FUNCTION` line with
`grep -rn 'DEFINE_ACTION_FUNCTION[A-Z_]*(' src | grep <name>`.

**On `Object` (callable from anywhere), `wadsrc/static/zscript/doombase.zs`:**

| Function | Declared | Native | Notes |
|---|---|---|---|
| `static void S_StartSound(Sound id, int channel, int flags = 0, float volume = 1, float attenuation = ATTN_NORM, float pitch = 0, float startTime = 0)` | `doombase.zs:135` | `src/sound/s_doomsound.cpp:404-416` | Unpositioned. §5.4. |
| `static void S_StartSoundAt(Vector3 pos, Sound id, int channel, int flags = 0, double volume = 1, double attenuation = ATTN_NORM, double pitch = 0, double startTime = 0)` | `doombase.zs:136` | `s_doomsound.cpp:418-438` | At a fixed world point. |
| `static void S_Sound(Sound id, int channel, float volume = 1, float attenuation = ATTN_NORM, float pitch = 0, float startTime = 0)` | `doombase.zs:134` (deprecated 4.3) | `s_doomsound.cpp:391-402` | Old form: low 3 bits of `channel` are the slot, the rest are flags (`:400`). |
| `static void S_PauseSound(bool notmusic, bool notsfx)` | `doombase.zs:137` | `s_sound.cpp:1777-1784` (body `:1764-1775`) | |
| `static void S_ResumeSound(bool notsfx)` | `doombase.zs:138` | `s_sound.cpp:1803-1809` (body `:1793-1801`) | Always resumes music (`:1795`). |
| `static bool S_ChangeMusic(String name, int order = 0, bool looping = true, bool force = false)` | `doombase.zs:139` | `src/scripting/vmthunks.cpp:2651-2659` | §11. |
| `static float S_GetLength(Sound id)` | `doombase.zs:140` | `src/sound/s_advsound.cpp:402-407` | Seconds. Loads the sound to measure it (`s_advsound.cpp:397-398`). |
| `static void MarkSound(Sound snd)` | `doombase.zs:141` | `s_advsound.cpp:1893-1899` | Marks for precache. Only useful inside `MarkPrecacheSounds` (§13). |
| `static void SetMusicVolume(float vol)` | `doombase.zs:143` | `src/scripting/vmthunks_actors.cpp:105-111` | Relative volume, clamped 0..2 (`src/common/audio/music/i_music.cpp:268-272`). |

**On `System`, `wadsrc/static/zscript/engine/base.zs`:**

| Function | Declared | Native |
|---|---|---|
| `static void StopMusic()` | `base.zs:242` | `src/common/scripting/interface/vmnatives.cpp:1259` |
| `static void StopAllSounds()` | `base.zs:243` | `vmnatives.cpp:1234` |
| `static bool SoundEnabled()` | `base.zs:244` | `vmnatives.cpp:1265` |
| `static bool MusicEnabled()` | `base.zs:245` | `vmnatives.cpp:1270` |

A native `System.PlayMusic` exists (`vmnatives.cpp:1245`) but **no ZScript declaration for it exists** in
`wadsrc/static/zscript` (`grep -rn PlayMusic wadsrc/static/zscript` finds nothing), so a mod cannot call it.

**Global read-only state:** `musplaying` (`base.zs:230`) is a `MusPlayingInfo` with `name`, `baseorder`,
`loop` (`base.zs:263-269`). That is everything a script can read about the current song.

**On `Actor`, `wadsrc/static/zscript/actors/actor.zs`:**

| Function | Declared | Native |
|---|---|---|
| `action clearscope void A_StartSound(sound s, int slot = CHAN_BODY, int flags = 0, double volume = 1, double attenuation = ATTN_NORM, double pitch = 0, double startTime = 0)` | `actor.zs:1199` | `vmthunks_actors.cpp:228-250`, body `s_doomsound.cpp:599-631` |
| `action clearscope void A_StartSoundIfNotSame(sound s, sound checkagainst, int slot = CHAN_BODY, ...)` | `actor.zs:1200` | `vmthunks_actors.cpp:253-282` |
| `action void A_SoundVolume(int slot, double volume)` | `actor.zs:1201` | `vmthunks_actors.cpp:184-201`, body `s_sound.cpp:1019-1039` |
| `action void A_SoundPitch(int slot, double pitch)` | `actor.zs:1202` | `vmthunks_actors.cpp:165-182`, body `s_sound.cpp:1057-1077` |
| `action void A_StopSound(int slot = CHAN_VOICE)` | `actor.zs:1204` | `vmthunks_actors.cpp:138-154` |
| `void A_StopAllSounds()` | `actor.zs:1205` (script: `A_StopSounds(0,0)`) | — |
| `void A_StopSounds(int chanmin, int chanmax)` | `actor.zs:1206` | `vmthunks_actors.cpp:156-163`, body `s_sound.cpp:933-950` |
| `clearscope bool IsActorPlayingSound(int channel, Sound snd = -1)` | `actor.zs:1209` | `vmthunks_actors.cpp:290-296`, body `s_sound.cpp:1151-1164` |
| `action clearscope void A_PlaySound(sound s = "weapons/pistol", int slot = CHAN_BODY, double volume = 1, bool looping = false, double attenuation = ATTN_NORM, bool local = false, double pitch = 0)` | `actor.zs:1198` (deprecated 4.3) | `vmthunks_actors.cpp:203-226`, body `s_doomsound.cpp:633-638` |
| `void A_PlayWeaponSound(sound s, bool fullvol = false)` | `actor.zs:1203` (deprecated 2.3, script wrapper) | — |
| `void A_PlaySoundEx(sound s, name slot, bool looping = false, int attenuation = 0)` | `actor.zs:1207` (deprecated 2.3) | `src/playsim/p_actionfunctions.cpp:709-744` |
| `void A_StopSoundEx(name slot)` | `actor.zs:1208` (deprecated 2.3) | `p_actionfunctions.cpp:746-756` |
| `void PlayActiveSound()` | `actor.zs:875` | `src/playsim/p_mobj.cpp:3552` |
| `void PlayPushSound()` | `actor.zs:882` | `p_mobj.cpp:3568` |
| `void PlayBounceSound(bool onFloor, double volume = 1)` | `actor.zs:886` | `vmthunks_actors.cpp:1919` |
| `void PlaySpawnSound(Actor missile)` | `actor.zs:791` | `p_mobj.cpp:7045` |
| `SeqNode StartSoundSequenceID(int sequence, int type, int modenum, bool nostop = false)` | `actor.zs:812` | `src/sound/s_sndseq.cpp:893` |
| `SeqNode StartSoundSequence(Name seqname, int modenum)` | `actor.zs:813` | `s_sndseq.cpp:966` |
| `void StopSoundSequence()` | `actor.zs:814` | `s_sndseq.cpp:1083` |
| `virtual void MarkPrecacheSounds()` | `actor.zs:487-501` | called from `s_doomsound.cpp:341-346` |
| `void A_Scream()`, `A_XScream()`, `A_ActiveSound()` | `actor.zs:1419`, `:1427`, `:1432` (script) | — |
| `void A_Pain()` | `actor.zs:1175` | `src/playsim/p_enemy.cpp:3189` |

`SoundAlert` (`actor.zs:727`) wakes monsters. It makes no audio and is not covered here.

Script virtuals that exist only to play a sound, and so can be overridden to change or silence it:
`PlayerLandedMakeGruntSound` (`actor.zs:1440`), `PlayDiveOrSurfaceSounds` (`actor.zs:1480`),
`Inventory.PlayPickupSound` (`wadsrc/static/zscript/actors/inventory/inventory.zs:1215`),
`Weapon.PlayUpSound` (`wadsrc/static/zscript/actors/inventory/weapons.zs:185`). The full list of virtuals is
in `15_EVENTS`.

**Names the task asked about that do not exist at this tag:** `CheckSoundPlaying`
(`grep -rn CheckSoundPlaying src wadsrc` finds nothing; use `IsActorPlayingSound`). No sound or music
function is declared on `Line`. No `S_StopSound` is declared in ZScript.

**On `Sector`, `wadsrc/static/zscript/mapdata.zs`:**

| Function | Declared | Native |
|---|---|---|
| `void SetEnvironment(String env)` | `mapdata.zs:595` | `src/scripting/vmthunks.cpp:1055-1066` |
| `void SetEnvironmentID(int envnum)` | `mapdata.zs:596` | `vmthunks.cpp:1042-1053` |
| `SeqNode StartSoundSequenceID(int chan, int sequence, int type, int modenum, bool nostop = false)` | `mapdata.zs:598` | `s_sndseq.cpp:916` |
| `SeqNode StartSoundSequence(int chan, Name seqname, int modenum)` | `mapdata.zs:599` | `s_sndseq.cpp:995` |
| `clearscope SeqNode CheckSoundSequence(int chan) const` | `mapdata.zs:600` | `s_sndseq.cpp:1065` |
| `void StopSoundSequence(int chan)` | `mapdata.zs:601` | `s_sndseq.cpp:1099` |
| `clearscope bool IsMakingLoopingSound() const` | `mapdata.zs:602` | `s_sndseq.cpp:1177` |
| flag `SECF_SILENT` | `mapdata.zs:448` | checked at `s_doomsound.cpp:480`, `:601` |

**On `LevelLocals` / `LevelInfo`, `doombase.zs`:** `Music` and `musicorder` (read-only, `:442-443`;
on `LevelInfo` `:349`, `:353`), `MusicVolume` (read-only, `:480`), `LightningSound` (`:441`),
`sndseqtotalctrl` (`:462`), `void SetInterMusic(String nextmap)` (`:497`, native `src/g_level.cpp:2341`).

**`SeqNode`, `wadsrc/static/zscript/sounddata.zs:2-19`:** `AreModesSameID` (`:13`, native
`s_sndseq.cpp:1574`), `AreModesSame` (`:14`, `:1594`), `GetSequenceName` (`:15`, `:449`), `AddChoice`
(`:16`, `:434`), `static GetSequenceSlot` (`:17`, `:1418`), `static MarkPrecacheSounds` (`:18`, `:1453`).

**On `PlayerPawn` / `PlayerInfo`, `wadsrc/static/zscript/actors/player/player.zs`:** `CheckMusicChange()`
(`:2858`, native `src/playsim/p_user.cpp:1208`), `CheckEnvironment()` (`:2859`, `p_user.cpp:1235`; it plays
the `*falling` scream, `p_user.cpp:1227-1231`), `MarkPlayerSounds()` (`:2862`,
`vmthunks_actors.cpp:1956`), `SetSubtitleNumber(int text, Sound id = 0)` (`:3146`).

### 2.4 Slots, flags and attenuation constants

**How this list was made:** read `enum ESoundFlags` at `base.zs:4-43`, the C++ enums at
`src/common/audio/sound/i_soundinternal.h:13-34` and `s_soundinternal.h:147-165`, then
`grep -n 'CHANF_<name>'` over `s_sound.cpp`, `s_doomsound.cpp` and `oalsound.cpp` for each use.

**Slots.** A slot is only an integer tag on a playing sound.

| Name | Value | Line | What the engine does with it |
|---|---|---|---|
| `CHAN_AUTO` | 0 | `base.zs:6` | For a sound with a source it turns on `CHANF_OVERLAP`, so nothing is cut and everything plays on slot 0 (`s_sound.cpp:537-542`). |
| `CHAN_WEAPON` | 1 | `base.zs:7` | Moved to slot 5 when called from the offhand weapon layer (§6). |
| `CHAN_VOICE` | 2 | `base.zs:8` | Used by the engine for see, pain, death and active sounds (§6). Default slot of `A_StopSound` (`actor.zs:1204`). |
| `CHAN_ITEM` | 3 | `base.zs:9` | Pickup sounds (`wadsrc/static/zscript/actors/inventory/inventory.zs:1239-1247`). |
| `CHAN_BODY` | 4 | `base.zs:10` | Default slot of `A_StartSound`. Also used by actor sound sequences, ambient things and quakes (`s_sndseq.cpp:126`, `s_advsound.cpp:1751`). |
| `CHAN_5` / `CHAN_OFFWEAPON` | 5 | `base.zs:11`, `:42` | QuestZDoom's offhand weapon slot (§6). |
| `CHAN_6`, `CHAN_7` | 6, 7 | `base.zs:12-13` | Free. |

For sector sequences the same numbers pick a height: 1 floor, 2 ceiling, 3 full height, 4 interior
(`src/sound/s_sndseq.h:13-16`, used at `s_doomsound.cpp:966-977`).

**Flags.** Pass them in the `flags` argument of `A_StartSound` / `S_StartSound`.

| Flag | Value | Line | What the engine does |
|---|---|---|---|
| `CHANF_LISTENERZ` | 8 | `base.zs:27` | Sound's height follows the listener's height (`s_doomsound.cpp:1041`, `:1111-1114`). Set automatically for non-3D sounds (`s_sound.cpp:609`). |
| `CHANF_MAYBE_LOCAL` | 16 | `base.zs:28` | With the `compat_silentpickup` option, only plays if the source is the listener (`s_doomsound.cpp:484-490`). |
| `CHANF_UI` | 32 | `base.zs:29` | Not paused, no reverb or water pitch, not saved (`s_sound.cpp:580-581`, `:293`). Also plays while sound is paused (`:565`). |
| `CHANF_NOPAUSE` | 64 | `base.zs:30` | Not paused in menus (`s_sound.cpp:580`, `oalsound.cpp:1522`, `:1533-1534`). |
| (`CHANF_AREA`) | 128 | `i_soundinternal.h:17`, **not in the ZScript enum** | Sector sounds: the source is the nearest point of the sector (`s_doomsound.cpp:1078-1084`) and the OpenAL source gets a 32-unit radius if the library supports it (`oalsound.cpp:525`, `:1469`). Sound sequences on sectors set it (`s_sndseq.cpp:183`). |
| `CHANF_LOOP` | 256 | `base.zs:31` | Loops. A looped sound that could not start keeps a silent placeholder and is retried (`s_sound.cpp:597-602`, `:1279-1283`). |
| `CHANF_NOSTOP` | 4096 | `base.zs:32` | `A_StartSound` only: do nothing if this actor already plays this sound on this slot (`s_doomsound.cpp:606`). |
| `CHANF_OVERLAP` | 8192 | `base.zs:33` | Do not stop what is on the slot (`s_sound.cpp:545`). |
| `CHANF_LOCAL` | 16384 | `base.zs:34` | Only the player who is viewing through this actor hears it, as an unpositioned sound at `ATTN_NONE` (`s_doomsound.cpp:611-620`). |
| `CHANF_TRANSIENT` | 32768 | `base.zs:35` | Not written to save games (`s_sound.cpp:293`). |
| `CHANF_FORCE` | 65536 | `base.zs:36` | Start a one-shot even while sound is paused (`s_sound.cpp:565`). |
| `CHANF_SINGULAR` | 0x20000 | `base.zs:37` | Same as `$singular` for this one call (`s_sound.cpp:491`). |
| `CHANF_LOOPING` | 4352 | `base.zs:40` | `CHANF_LOOP \| CHANF_NOSTOP`. The safe way to keep a loop alive by calling every tic. |
| `CHAN_PICKUP` | 19 | `base.zs:21` | Legacy slot-plus-flag value for `A_PlaySound`. The comment says not to use it with `A_StartSound`. |

The old names `CHAN_LISTENERZ`, `CHAN_MAYBE_LOCAL`, `CHAN_UI`, `CHAN_NOPAUSE`, `CHAN_LOOP`, `CHAN_NOSTOP`,
`CHAN_OVERLAP` (`base.zs:16-23`) have the same values and exist for `A_PlaySound`.

Internal flags a mod never passes: `CHANF_IS3D` 1, `CHANF_EVICTED` 2, `CHANF_FORGETTABLE` 4,
`CHANF_JUSTSTARTED` 512, `CHANF_ABSTIME` 1024, `CHANF_VIRTUAL` 2048 (`i_soundinternal.h:23-28`).

**Attenuation.** The number is a scale on distance, not a mode.

| Constant | Value | Line | Effect |
|---|---|---|---|
| `ATTN_NONE` | 0 | `base.zs:46` | The sound is not 3D at all: full volume, no panning (`s_sound.cpp:588-595`). |
| `ATTN_NORM` | 1 | `base.zs:47` | Distances used as they are. |
| `ATTN_IDLE` | 1.001 | `base.zs:48` | Almost the same as `ATTN_NORM`. |
| `ATTN_STATIC` | 3 | `base.zs:49` | Distances count three times, so the sound dies three times sooner. |

Any positive number works. The backend divides the rolloff distances by it (`oalsound.cpp:1406`,
`:1414-1415`) or multiplies the distance by it for the manual curves (`oalsound.cpp:1446`).

### 2.5 Actor sound properties

**How this list was made:** `grep -n -i 'sound' wadsrc/static/zscript/actors/actor.zs`, the inventory,
weapon and player files, and `grep -n -i 'FULLVOL\|NOSKIN\|NOBOUNCESOUND' src/scripting/thingdef_data.cpp`.

| Property | Field / property line | Played by | Slot, attenuation |
|---|---|---|---|
| `SeeSound` | `actor.zs:226`, `:335` | `A_Look` family, `src/playsim/p_enemy.cpp:2028-2037`, `:2210-2219`; also the spawn sound of a missile, `src/playsim/p_mobj.cpp:7025-7033` | `CHAN_VOICE`; `ATTN_NONE` or `ATTN_NORM` by branch |
| `AttackSound` | `actor.zs:224`, `:336` | `p_actionfunctions.cpp:810`, `p_enemy.cpp:2639-2640` | `CHAN_WEAPON`, `ATTN_NORM` |
| `PainSound` | `actor.zs:227`, `:339` | `A_Pain`, `p_enemy.cpp:3189` | — |
| `DeathSound` | `actor.zs:225`, `:340` | `A_Scream`, `actor.zs:1419-1425` | `CHAN_VOICE`; `ATTN_NONE` for `+BOSS` or `+FULLVOLDEATH` |
| `ActiveSound` | `actor.zs:228`, `:341` | `A_ActiveSound` `actor.zs:1432-1438`; `PlayActiveSound` `p_mobj.cpp:3545` | `CHAN_VOICE` |
| `UseSound` | `actor.zs:229`; property only on Inventory, `inventory.zs:44` | not traced here | — |
| `BounceSound`, `WallBounceSound` | `actor.zs:230-231`, `:337-338` | `p_mobj.cpp:1736-1757` | `CHAN_VOICE`, `ATTN_IDLE` |
| `CrushPainSound` | `actor.zs:232`, `:342` | `src/playsim/p_map.cpp:6935` | — |
| `HowlSound` | `actor.zs:284`, `:316` | `p_mobj.cpp:3358` | `CHAN_BODY` |
| `MeleeSound` | `actor.zs:292`, `:308` | not traced here | — |
| `RipSound` | `actor.zs:293`, `:375` (default `misc/ripslop`, `:447`) | `p_map.cpp:1365` | `CHAN_BODY`, `ATTN_IDLE` |
| `PushSound` | `actor.zs:297`, `:343` | `p_mobj.cpp:3562` | `CHAN_BODY` |
| `Inventory.PickupSound` | `inventory.zs:28`, `:43` | `PlayPickupSound`, `inventory.zs:1215-1247` (virtual) | `CHAN_ITEM`, `CHANF_MAYBE_LOCAL` |
| `Weapon.UpSound`, `Weapon.ReadySound` | `wadsrc/static/zscript/actors/inventory/weapons.zs:20`, `:60`, `:65` | `weapons.zs:185-189`, `:407-411` | `CHAN_WEAPON` |
| `PuzzleItem.FailSound` | `wadsrc/static/zscript/actors/inventory/inv_misc.zs:104`, `:108` | — | — |
| `Player.SoundClass` | `player.zs:29`, `:128`; native property `src/scripting/thingdef_properties.cpp:1467` | picks the player sound set (§4.7) | — |

Flags: `FULLVOLACTIVE` (`src/scripting/thingdef_data.cpp:189`), `FULLVOLDEATH` (`:198`), `FULLVOLSEE`
(`:333`), `NOSKIN` (`:231`), `NOBOUNCESOUND` (`:404`).

All nine native fields are plain `sound` variables. A script may assign them at runtime
(`self.PainSound = "rs/boss/pain2";`).

### 2.6 MAPINFO, GAMEINFO and other lumps

**How this list was made:** `grep -n -i 'music\|sound\|sndseq\|sndinfo\|precache\|environment'
src/gamedata/g_mapinfo.cpp src/gamedata/gi.cpp`.

| Key | Where | Parser |
|---|---|---|
| `music = "name"` / `"name:order"` / `"name", order` | map | `g_mapinfo.cpp:1160-1164`, format at `:772-788` |
| `intermusic` | map | `g_mapinfo.cpp:1166-1170` |
| `mapintermusic = "nextmap", "music"` | map | `g_mapinfo.cpp:1172-1182` |
| `music` | cluster | `g_mapinfo.cpp:874-878` |
| `textmusic` (exit text) | map | `g_mapinfo.cpp:1470-1477` |
| `lightningsound` | map | `g_mapinfo.cpp:1018-1023` |
| `PrecacheSounds = "a", "b", ...` | map | `g_mapinfo.cpp:1322-1338` |
| `sndseq = "lump"` | map | `g_mapinfo.cpp:1394-1399` |
| `sndinfo` / `soundinfo = "lump"` | map | `g_mapinfo.cpp:1401-1413` |
| `defaultenvironment = "Name"` or `= id1, id2` | map | `g_mapinfo.cpp:1497-1525` |
| `noautosequences` / `autosequences` | map | `g_mapinfo.cpp:1791-1792` |
| `pausemusicinmenus` | map | `g_mapinfo.cpp:1825`, used at `src/p_tick.cpp:69` |
| `compat_sectorsounds`, `compat_soundcutoff`, `compat_soundtarget` | map | `g_mapinfo.cpp:1879`, `:1895`, `:1872` |
| `titleMusic`, `finaleMusic`, `intermissionMusic` (`"name:order"`) | GAMEINFO | `src/gamedata/gi.cpp:382`, `:387`, `:415`, format `:256-268` |
| `chatSound`, `quitSound` | GAMEINFO | `gi.cpp:386`, `:400` |
| `precachesounds` | GAMEINFO | `gi.cpp:394` |
| `noloopfinalemusic` | GAMEINFO | `gi.cpp:420` |
| `MUSINFO` lump: `MAPNAME  n music  n music ...` | lump | `s_advsound.cpp:1858-1890` |
| `SNDCURVE` lump | lump | `s_doomsound.cpp:218-225`; used by `$rolloff ... custom` (`s_sound.cpp:1318-1321`) |
| `REVERBS` lump | lump | `src/common/audio/sound/s_reverbedit.cpp:542-547` |
| `SNDSEQ` lump | lump | `s_sndseq.cpp:589` |

Things: `AmbientSound` 14001-14064 with the slot built in, 14065 with the slot in `args[0]`
(`wadsrc/static/mapinfo/common.txt:157-221`), `SoundSequence` 14066 (`:222`), `AmbientSoundNoGravity`
14067 (`:223`), `MusicChanger` 14101-14164 and 14165 (`:224-288`), `SoundEnvironment` 9048 (`:67`).

### 2.7 ACS (pointers only; ACS as a whole belongs to report `20_MAPS_LEVELS`)

`SoundSequenceOnActor/OnSector/OnPolyobj` (`src/playsim/p_acs.cpp:5705`, `:5732`, `:5749`), `PlaySound` and
`PlayActorSound` (`:5958-5959`), `StopSound` (`:6007`), `SoundVolume` (`:6029`), `SetMusicVolume` (`:6572`),
and the p-codes `PCD_MUSICCHANGE` (`:8943`), `PCD_SECTORSOUND` (`:8961`), `PCD_AMBIENTSOUND` (`:8986`),
`PCD_LOCALAMBIENTSOUND` (`:8997`), `PCD_ACTIVATORSOUND` (`:9008`), `PCD_SOUNDSEQUENCE` (`:9028`),
`PCD_THINGSOUND` (`:9179`), `PCD_SETMUSIC` to `PCD_LOCALSETMUSICDIRECT` (`:9462-9480`).

**`SoundSequenceOnPolyobj` is the only script entry point that starts a sound on a polyobject.** ZScript
has none (§9).

### 2.8 Player-facing sound cvars

Listed so a mod knows what the player can change. All are user config cvars; this report does not cover
whether a mod may write them (that is `24_CVARS`).

| CVar | Default | Line | Effect |
|---|---|---|---|
| `snd_channels` | 128, minimum 64 | `oalsound.cpp:55-58` | Number of OpenAL sources requested (§7.5). |
| `snd_efx` | false | `oalsound.cpp:61` | Reverb and the underwater low-pass. Read at sound init (`:768`). |
| `snd_waterreverb` | true | `oalsound.cpp:59` | Underwater reverb, needs `snd_efx`. |
| `snd_hrtf` | -1 (let OpenAL decide) | `src/common/audio/sound/i_sound.cpp:63`, used `oalsound.cpp:628-637` | HRTF request. |
| `snd_pitched` | false | `s_sound.cpp:53` | Enables `$pitchshift` randomness. |
| `snd_enabled` | true | `s_sound.cpp:49` | Off: no sound starts (`s_sound.cpp:420`). |
| `snd_mastervolume` | 0.5 | `i_sound.cpp:91` | |
| `snd_sfxvolume` | 1 | `i_sound.cpp:110` | |
| `snd_musicvolume` | 1 | `i_music.cpp:73` | At 0 the song is only recorded, not opened (`music.cpp:756-763`). |
| `mus_enabled` | true | `i_music.cpp:100` | |
| `snd_mididevice` | -5 | `src/common/audio/music/music_midi_base.cpp:44`, `:93` | Default MIDI synth. |

---

## 3. Defining sounds

**What it does.** SNDINFO maps a logical name to a sound lump. Scripts and properties use the logical
name. Defining a name twice replaces the lump and keeps the other settings
(`s_advsound.cpp:425-463`). A name that a SNDINFO command mentions
(`$limit`, `$random`, ...) but no line maps to a lump is a "tentative" entry: it exists, has no lump and
plays nothing (`s_sound.cpp:1573-1582`, `src/common/audio/sound/s_soundinternal.h:362-366`).

**Formats for sound effects.** The loader tries, in order: Creative VOC (`s_sound.cpp:753-756`), raw
(`:758-761`), Doom DMX (`:763-768`), then hands the bytes to the decoder that ZMusic provides
(`s_sound.cpp:772` to `oalsound.cpp:1129`). The result must be 8-bit or 16-bit, mono or stereo, or the
sound is rejected (`oalsound.cpp:1140-1157`). On Quest that decoder tries libsndfile first and mpg123
second (`ZMusic:source/decoder/sounddecoder.cpp:45-62`; both are switched on at
`ZMusic:source/Android_zmusic.mk:10`), and accepts mono or stereo only
(`ZMusic:source/decoder/sndfile_decoder.cpp:129`, `ZMusic:source/decoder/mpg123_decoder.cpp:136`). So an
MP3 sound effect is decodable on Quest. By its build files the Quest libsndfile also has WAV, FLAC and
Ogg Vorbis (§11.5).

**Loop points.** If the file carries loop tags, `FindLoopTags` reads them (`oalsound.cpp:1121`) and they
are applied when the OpenAL build supports `AL_SOFT_loop_points` (`oalsound.cpp:1225-1231`). Without it
the whole file loops. The Quest OpenAL lists that extension (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALc.c:381`). The tag reader
only looks inside FLAC and Ogg files (`ZMusic:source/streamsources/music_libsndfile.cpp:385-394`), for
the comment tags `LOOP_START`, `LOOP_END` and `LOOP_LENGTH` (`:230-232`); a value with a colon is a time,
a bare number is a sample count (`:84-93`).

**Minimal example (SNDINFO):**

```
// plain mappings. This lump uses no "=", so no line in it may use one.
rs/laser        rslaser
rs/hit1         rshit1
rs/hit2         rshit2
rs/hit3         rshit3
rs/boss/roar    rsroar
rs/pickup       rspkup
rs/announce     rsannc

$random    rs/hit        { rs/hit1 rs/hit2 rs/hit3 }
$limit     rs/hit        8 512
$limit     rs/laser      0
$volume    rs/laser      0.6
$pitchset  rs/hit        0.9 1.15
$rolloff   rs/boss/roar  linear 512 4096
$singular  rs/announce
$alias     rs/pickup2    rs/pickup
```

**Gotchas.**

- The `=` rule is per lump and set by the first mapping (`s_advsound.cpp:1144-1151`). Mixing styles in one
  lump is a parse error.
- A sound named in `$playersound` cannot later be defined as a normal sound, and the reverse
  (`s_advsound.cpp:433-441`, `:1191-1194`).
- Sound 0 is "no sound" (`s_advsound.cpp:598`). A name lookup that fails returns sound 0
  (`s_sound.cpp:1461-1468`), and starting sound 0 does nothing (`s_sound.cpp:420`). A typo is silent.

---

## 4. SNDINFO features one by one

### 4.1 `$random` and `$alias`

A random header picks one entry each time it is played (`s_sound.cpp:361-365`,
`s_doomsound.cpp:1192-1200`). Entries may be random lists themselves (the pick loops while the result is a
header, `s_doomsound.cpp:1194`). The header's own `$attenuation` multiplies with the picked sound's
(`s_sound.cpp:364`, `:476`). `$limit` on the header is used; if the header has none (aliases store -1),
the target's limit is used (`s_sound.cpp:458-464`). **Write `$limit` after the `$random` line**: `$random`
resets the header's limit to -1 (`s_sound.cpp:1708`, `s_advsound.cpp:1029`), so a `$limit` written before it
is lost.

`IsActorPlayingSound` and `A_StopSound`-by-sound compare the **name you started**, not the entry that was
picked (`OrgID`, `s_sound.cpp:1157`, `:917`). So asking for `rs/hit` works; asking for `rs/hit2` does not.

### 4.2 `$volume`, `$attenuation`, `$rolloff`

- `$volume` multiplies; the product is clamped to 1 (`s_sound.cpp:438`).
- `$attenuation` multiplies the caller's attenuation (`s_sound.cpp:476`). `$attenuation x 0` makes a sound
  unpositioned everywhere it is played.
- `$rolloff` sets the distance curve. The stock default is `$rolloff * 200 1200`
  (`wadsrc/static/sndinfo.txt:51`): full volume inside 200 units, silent at 1200, on the Doom curve.

| Type | Curve (`s_sound.cpp:1292-1323`) |
|---|---|
| (no keyword) | Keeps the type the entry already had (`s_advsound.cpp:980-1003`); a fresh entry is type 0, the Doom curve (`s_soundinternal.h:16`): linear distance fraction pushed through `(10^v - 1) / 9` (`:1322`). |
| `linear` | Straight line from min to max (`:1314-1317`). |
| `log` | Inverse distance; the second number is a rolloff **factor**, not a max distance, and the sound never reaches silence (`:1303-1306`). |
| `custom` | Looks the volume up in the `SNDCURVE` lump (`:1318-1321`). Falls back to the Doom curve when there is no such lump. |

A rolloff passed by the engine (ambient things with min/max args) beats the sound's own, which beats the
global one (`s_sound.cpp:479-488`).

### 4.3 `$limit` and `$singular`

`$limit name N [range]` allows N copies within `range` units of the new sound (`s_advsound.cpp:871-885`,
check at `s_sound.cpp:826-851`). Details that matter:

- The default is N = 2, range 256 (§1 fact 2).
- N = 0 means unlimited (`s_sound.cpp:504`).
- The squared range is divided by the attenuation, so a far-carrying sound has a wider exclusion zone,
  and at `ATTN_NONE` every copy on the level counts (`s_sound.cpp:846-851`).
- Copies are counted per **resolved** sound (`s_sound.cpp:835`). With a `$random` list, the header's N
  applies to each entry separately: `$limit rs/hit 8` allows eight of `rs/hit1` and eight of `rs/hit2`.
- Sounds from the listener itself and unpositioned sounds are never limited (`s_sound.cpp:498-501`).
- Restarting the same sound on the same slot of the same actor is always allowed (`s_sound.cpp:839-843`).
- A blocked one-shot simply does not play. A blocked loop is kept silent and retried
  (`s_sound.cpp:512-515`, `:597-602`).

`$singular` (or `CHANF_SINGULAR`) blocks a start when any copy started under that name is playing anywhere
(`s_sound.cpp:491-494`, `:797-807`).

**For an arcade mod:** twenty enemies dying in one tic within 256 units of each other, with one death
sound, produce two sounds. Either raise the limit (`$limit rs/enemy/die 6`) or accept it as free voice
management.

### 4.4 `$pitchshift`, `$pitchshiftrange`, `$pitchset`

Order of precedence when a sound starts (`s_sound.cpp:570`, `:379-396`):

1. A `pitch` argument above 0 in `A_StartSound` wins.
2. Else `$pitchset`: fixed pitch, or a uniform random pick between the two numbers.
3. Else `$pitchshift`, **only when the player has `snd_pitched` on**.
4. Else 1.0.

Do not design on `$pitchshift`. Use `$pitchset name lo hi`, which does not depend on the player's setting.

### 4.5 `$musicvolume`, `$musicalias`, `$mididevice`, `$modplayer`

All four are looked up when a song is opened (`music.cpp:773-776`). `$musicvolume` scales the samples of
that song in the stream callback (`music.cpp:218-235`). `$musicalias` is applied in the name lookup
(`s_doomsound.cpp:165-174`); it is skipped when a later-loaded file ships its own music lump of the
aliased name (`s_advsound.cpp:1055-1068`).

### 4.6 `$ambient`

`$ambient` fills a numbered slot (`s_advsound.cpp:680-769`). An `AmbientSound` thing plays its slot from
`args[0]` on its own `CHAN_BODY` (`s_advsound.cpp:1709-1779`):

- `point [atten]` is a 3D sound; `surround` and `world` are unpositioned (`:700-737`).
- `continuous` loops; `random min max` and `periodic secs` are in seconds (`:739-760`).
- `args[1]` scales volume in percent, `args[2]`/`args[3]` are min/max distance with linear rolloff,
  `args[4]` multiplies both (`:1742-1763`).
- `Activate` / `Deactivate` start and stop it (`:1788-1848`).

A mod does not need map editing to use it: spawn the class and set `args[0]`. A plain actor running
`A_StartSound(..., CHANF_LOOPING)` does the same job with less indirection.

### 4.7 Player sounds

Names that start with `*` in stock data are "player sounds": one logical name that resolves to a
different lump per sound class and gender.

- Resolution: `S_FindSkinnedSound` takes the sound class and gender from the actor's player
  (`s_advsound.cpp:1527-1543`). The class is the engine-side per-player override
  string if one is set, else the active skin's name (unless the pawn has `+NOSKIN`), else the pawn's
  `Player.SoundClass`, else `"player"` (`s_advsound.cpp:1504-1518`).
- Fallback chain: same class other gender, then male, then the default class
  (`s_advsound.cpp:1353-1404`).
- On a non-player actor the name resolves with class `"player"` (`s_advsound.cpp:1537-1540`).
- Stock Doom definitions: `wadsrc/static/filter/game-doomchex/sndinfo.txt:22-59`.

Names the engine itself asks for (found with `grep -rhn -o '"\*[a-z0-9-]*"' src wadsrc/static/zscript`):
`*death`, `*xdeath`, `*gibbed`, `*wimpydeath`, `*crazydeath`, `*burndeath`, `*pain100`, `*pain75`,
`*pain50`, `*pain25`, `*grunt`, `*land`, `*jump`, `*fist`, `*fistgrunt`, `*usefail`, `*puzzfail`,
`*keytry`, `*falling`, `*splat`, `*dive`, `*surface`, `*gasp`, `*poison`, `*drainhealth`, `*regenerate`,
`*evillaugh`. `A_Pain` builds `*pain25/50/75/100` from health (`p_enemy.cpp:3189-3204`).

```
// SNDINFO: a new sound class for a mod player
$playersound    rspilot  male  *death    rspdie
$playersound    rspilot  male  *pain100  rsppain
$playersounddup rspilot  male  *pain75   *pain100
$playersounddup rspilot  male  *pain50   *pain100
$playersounddup rspilot  male  *pain25   *pain100
$playersound    rspilot  male  *grunt    dsempty     // silent on purpose
$playeralias    rspilot  male  *jump     rs/pickup   // reuse a normal sound
```

```
class RSPilot : DoomPlayer
{
    Default { Player.SoundClass "rspilot"; }
}
```

---

## 5. Playing sounds from ZScript

### 5.1 `A_StartSound`

What happens, in order (source reading of `s_doomsound.cpp:599-621`, `:478-498`, `s_sound.cpp:408-631`):

1. Nothing plays if the actor is null, is being destroyed, is on another level, or stands in a
   `SECF_SILENT` sector (`s_doomsound.cpp:480-482`, `:601`).
2. `CHANF_LOCAL`: only if this machine is viewing through the actor; then it becomes an unpositioned
   sound (`s_doomsound.cpp:611-620`).
3. `CHANF_NOSTOP`: return if the actor already plays this sound on this slot (`s_doomsound.cpp:606`).
4. Volume times `$volume`, clamped to 1; 0 or less plays nothing (`s_sound.cpp:438-440`).
5. Aliases, random lists and player sounds are resolved (`s_sound.cpp:451-473`).
6. `$singular` and `$limit` checks (`s_sound.cpp:491-507`).
7. The sound is loaded if it was not (`s_sound.cpp:518`). **This is a file read and decode on the game
   thread.** Precache instead (§13).
8. Whatever this actor has on this slot is stopped, unless overlap (`s_sound.cpp:545-562`).
9. While sound is paused, one-shots are dropped unless `CHANF_UI`, `CHANF_NOPAUSE` or `CHANF_FORCE`
   (`s_sound.cpp:565-568`).
10. `startTime` (seconds) is clamped to the length, or wrapped for loops (`s_sound.cpp:583-586`).
11. With attenuation above 0 it becomes a 3D source at the actor; otherwise a flat one
    (`s_sound.cpp:588-595`).

The sound then follows the actor every tic (`s_sound.cpp:1258-1273`). When the actor is destroyed its
one-shots stay at the last position and its loops stop (`src/playsim/p_mobj.cpp:5305`,
`s_doomsound.cpp:701-706`, `s_sound.cpp:980-1011`). With `compat_soundcutoff` on, all of its sounds stop.

```
class RSDrone : Actor
{
    States
    {
    Spawn:
        DRON A 1 A_StartSound("rs/laser", CHAN_6, CHANF_LOOPING, 0.5, ATTN_NORM);
        Loop;
    Death:
        DRON B 0 A_StopSound(CHAN_6);
        DRON B 6 A_StartSound("rs/hit", CHAN_BODY, CHANF_OVERLAP, 1.0, ATTN_NORM, 1.1);
        Stop;
    }
}
```

### 5.2 Changing a playing sound

- `A_SoundVolume(slot, v)`: clamps to 0..1 and applies to every sound this actor has on that slot
  (`s_sound.cpp:1019-1039`).
- `A_SoundPitch(slot, p)`: applies to every sound on that slot, floor 0.0001 (`s_sound.cpp:1057-1077`).
  An engine hum that follows speed is one loop plus one `A_SoundPitch` per tic.
- There is no call to change attenuation, rolloff or start offset of a playing sound. Restart it.

```
// thruster hum whose pitch follows speed
override void Tick()
{
    Super.Tick();
    A_StartSound("rs/laser", CHAN_7, CHANF_LOOPING, 0.4);
    A_SoundPitch(CHAN_7, 0.8 + 0.6 * min(1.0, Vel.Length() / 20.0));
}
```

### 5.3 Stopping and asking

- `A_StopSound(slot)` stops that slot only. Slot 0 stops what was started with `CHAN_AUTO`
  (`s_sound.cpp:915-920`).
- `A_StopSounds(lo, hi)` stops a slot range; `(0, 0)` stops everything on the actor
  (`s_sound.cpp:935-946`).
- `IsActorPlayingSound(slot, snd)`: slot 0 means any slot, and the default `snd` means any sound
  (`s_sound.cpp:1157`). With the `compat_magicsilence` option on, every slot check becomes "any slot"
  (`s_doomsound.cpp:758-765`).

### 5.4 Sounds without an actor

**`S_StartSound`** plays with no source. Consequences, all from `s_sound.cpp`:

- It is never 3D, whatever attenuation you pass (`:588`).
- It is never limited by `$limit` (`:498-501`) and gets the high priority (`:527-530`).
- **It never cuts an earlier sound on the same slot.** The stop step is skipped for unsourced sounds
  (`:545`). Ten calls give ten overlapping sounds.
- **A mod cannot stop one.** No ZScript function reaches the unsourced-stop routine
  (`s_sound.cpp:887-900`). Only `System.StopAllSounds()` does, and it stops everything
  (`vmnatives.cpp:1229-1238`). **Never start an unsourced loop.** Put loops on an actor.
- **One side door, HACK, by code reading, not run.** The line special `SendToCommunicator` (174,
  `src/playsim/actionspecials.h:164`) calls the unsourced stop for slot `CHAN_VOICE` only
  (`src/playsim/p_lnspec.cpp:3257`). It runs only when the activator is a player who holds a `Communicator`
  item and is the local view (`p_lnspec.cpp:3245`, `:3255`). `Level.ExecuteSpecial` can call it
  (`doombase.zs:489`). Side effects: it then plays `svox/voc<arg0>` if that sound exists, sets the log text
  unless the fourth argument is non-zero, and prints `TXT_COMM<arg2>` if that string exists (0 and 1 do)
  (`p_lnspec.cpp:3248-3269`). It does not reach other slots or point sounds.

**`S_StartSoundAt(pos, ...)`** plays at a fixed point (`s_doomsound.cpp:418-422`). It is 3D, obeys
`$limit`, and a second call on the same slot cuts the first only when the point is exactly the same and the
slot is not `CHAN_AUTO` (`s_sound.cpp:545-553`). It cannot be moved or stopped individually either.

**`System.StopAllSounds()`** stops every channel, including other actors' loops and ambient things
(`s_sound.cpp:958-972`). Sequences and `CHANF_LOOPING`-every-tic patterns start again by themselves;
one-time loops do not.

**`S_PauseSound(notmusic, notsfx)` / `S_ResumeSound(notsfx)`** pause and resume. The engine calls the same
functions when a menu opens (`src/p_tick.cpp:69`), so a mod that pauses sound should expect the engine to
resume it on its own schedule. Sounds flagged `CHANF_NOPAUSE` or `CHANF_UI` keep playing
(`oalsound.cpp:1522`, `:1533-1534`).

---

## 6. Engine-owned slots, and the offhand slot

The engine plays its own sounds on fixed slots of the same actor your script uses:

| Slot | Engine use | Line |
|---|---|---|
| `CHAN_VOICE` (2) | see, pain, death, active, bounce, player grunts | §2.5 |
| `CHAN_WEAPON` (1) | attack sound, weapon up/ready | §2.5 |
| `CHAN_ITEM` (3) | pickups, on the toucher | `inventory.zs:1239-1247` |
| `CHAN_BODY` (4) | actor sound sequences, ambient things, rip, howl, push, quake | `s_sndseq.cpp:126`, `s_advsound.cpp:1751` |
| `CHAN_5` | **offhand weapon** | below |

**The offhand rule (QuestZDoom-specific).** When `A_StartSound`, `A_StartSoundIfNotSame`, `A_PlaySound`,
`A_StopSound`, `A_SoundVolume` or `A_SoundPitch` is called **from a state of the offhand weapon layer**
with slot `CHAN_WEAPON`, the engine rewrites the slot to `CHAN_OFFWEAPON` (5)
(`vmthunks_actors.cpp:143-150`, `:171-178`, `:190-197`, `:214-222`, `:239-246`, `:271-278`). The missile
spawn sound does the same (`p_mobj.cpp:7528`). So two weapons firing at once do not cut each other.

Consequences for a mod:

- On a player, **slot 5 is taken**. Use 6 and 7 for your own long sounds.
- The rewrite only happens for calls from a psprite state. A call from `Tick`, an event handler or an
  inventory item is not rewritten; pass `CHAN_OFFWEAPON` yourself there. Report 08 §3 and the melee deep
  dive say the same.
- The psprite information only travels through a call on the implicit `self` made **from an action
  function**. A call written as `someactor.A_StartSound(...)`, or made from a non-action helper method, gets
  a null state info and is not rewritten (`src/common/scripting/backend/codegen.cpp:10133-10143`,
  `src/common/scripting/vm/vm.h:772`).
- Only the layer whose id is exactly `PSP_OFFHANDWEAPON` counts (`src/playsim/p_pspr.h:58`). Other overlay
  layers of the offhand weapon are not rewritten.

---

## 7. 3D positioning and attenuation

### 7.1 Where a sound is

| Source | Position used | Line |
|---|---|---|
| Actor | The actor's origin `Pos()` (its feet), moved every tic; velocity is passed but unused (no doppler) | `s_doomsound.cpp:1052-1068` |
| Fixed point | The point given; with `CHANF_LISTENERZ` the height is the listener's | `s_doomsound.cpp:1036-1042` |
| Sector, area sound | Nearest point of the sector to the listener, or the listener's own XY when inside it | `s_doomsound.cpp:939-962`, `:1078-1084` |
| Sector, not area | The sector's centre, at the listener's height | `s_doomsound.cpp:1085-1091` |
| Polyobject | Nearest point on its walls | `s_doomsound.cpp:991-1003`, `:1096-1108` |
| None | On top of the listener | `s_soundinternal.h:171` |

Sources seen through a linked portal are shifted by the portal displacement between the listener's group
and the source's (`s_doomsound.cpp:1058-1059`). Nothing else about the level affects a sound: **there is no
occlusion.** Walls, doors and closed sectors do not muffle or block (no geometry test exists anywhere in
`CalcPosVel`, `s_doomsound.cpp:1012-1117`).

### 7.2 How loud

The backend sets up each 3D source like this (`oalsound.cpp:1380-1474`):

- `log` rolloff: OpenAL inverse-distance model, reference distance `min / attenuation`
  (`:1403-1410`).
- `linear` rolloff, when the library has per-source distance models: OpenAL linear model
  (`:1411-1418`).
- Doom and custom curves (and linear without that extension): the engine computes the gain itself each
  update and fakes it through the reference distance (`:1419-1452`, update at `:1731-1735`).
- Final gain is `effects volume * sound volume`, capped at the effects volume (`:1473-1474`).
- A source closer than 0.0004 units to the listener is played head-relative, with no panning
  (`:1454-1458`). A sound started on the listener's own actor is therefore centred.

### 7.3 Panning and HRTF

Direction comes from OpenAL's own spatializer with the listener orientation of §8. The engine asks for
HRTF according to `snd_hrtf` when the library offers `ALC_SOFT_HRTF` (`oalsound.cpp:599`, `:628-637`); the
default leaves the choice to the library.

**On Quest `snd_hrtf` does nothing.** The Quest OpenAL's device extension list has no `ALC_SOFT_HRTF`
(`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALc.c:346-349`), so the engine never sends the request. That library has its own HRTF
mixer, switched only by an `hrtf` key in an OpenAL config file, default off (`Alc/ALc.c:1251-1252`). The
config is read from `/etc/openal/alsoft.conf`, `$HOME/.alsoftrc` or the file named by `$ALSOFT_CONF`
(`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/alcConfig.c:230-249`); the launcher ships no such file and sets no such variable (§7.6).
So a stock Quest install mixes with plain stereo panning (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALu.c:677-680`, `:754-755`): left and right
are told apart, front and back and up and down are not.

### 7.4 Mono on Quest

`-D__MOBILE__` is set for the Quest build (`mobile/Android_src.mk:9`). Under it `LoadSound` sets
`monoize = true` (`oalsound.cpp:1107-1108`), picks a mono buffer format for every file
(`:1135-1143`) and averages the channels after decoding (`:1175-1202`). The source comment says 3D sounds
were too loud otherwise and that this "is making all sounds mono for now".

So on Quest a stereo stinger, a stereo ambience bed or a stereo UI sound played as a **sound effect** is
mono. This applies to files that go through the decoder; DMX and raw lumps are mono anyway
(`s_sound.cpp:760`, `:767`). Music is not loaded through this function. **If you need stereo, the safe
choice is the music track.**

**HACK, by code reading, not run: stereo Creative VOC.** A lump that starts with `Creative Voice File` is
loaded by `LoadSoundVoc`, not by `LoadSound` (`s_sound.cpp:753-756`). That loader reads the channel count
from a type 9 VOC block and hands the PCM to `LoadSoundRaw`
(`src/common/audio/sound/i_sound.cpp:426-440`, `:490`; a type 8 block does not work, the data block after it
sets one channel again, `:379`), which makes a stereo buffer for two channels and has
no `__MOBILE__` downmix (`oalsound.cpp:1050-1060`). Only 8-bit and 16-bit PCM are accepted
(`i_sound.cpp:433-437`). So a stereo PCM VOC should stay stereo on Quest. The mobile comment at
`oalsound.cpp:1107` says 3D sounds were "very loud" without the downmix, so use it only for unpositioned
sounds (`ATTN_NONE` or `S_StartSound`). On-device result: "Not settled" 10.

The library side of this is now read: the Quest OpenAL gives a source with a non-mono buffer the
"non-attenuated" update routine (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/OpenAL32/alSource.c:591-594`), which maps the two channels
to front left and front right and applies no distance or direction (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALu.c:64-70`). So a
stereo buffer on Quest is never positioned, even when started at `ATTN_NORM` on an actor.

### 7.5 The channel limit

- The engine asks OpenAL for `snd_channels` mono sources (default 128, floor 64) and allocates
  `min(snd_channels, what the device reports)` (`oalsound.cpp:55-58`, `:735-743`).
- **On Quest the device reports 256** (255 mono plus 1 stereo): the device default is 256 sources
  (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALc.c:2481`, `:2615-2616`, `:2626-2627`), the engine's request for one stereo source
  leaves 255 mono (`Alc/ALc.c:1170-1176`), and the source table is capped at that number
  (`Alc/ALc.c:1478`). So with the default `snd_channels` the Quest build has **128 sources**, and a player
  who raises `snd_channels` gets at most 256. The number could only differ if an OpenAL config file with a
  `sources` key existed on the headset; nothing in the build installs one (§7.6).
- A logical channel list in the engine tracks every playing sound, plus silent placeholders for evicted
  loops (`s_sound.cpp:212-237`).

**When every source is busy** (`oalsound.cpp:1281-1287`, `:1386-1397`, `:2142-2158`):

1. The engine finds the "lowest" playing channel: lowest priority first, then the one farthest from the
   listener.
2. A new **unpositioned** sound always takes that source.
3. A new **3D** sound takes it only if the victim has lower priority, or equal priority and is farther
   away than the new sound. Otherwise the new sound does not start.

Priority has two values: 80 for unpositioned sounds and sounds on the listener's own actor, 0 for
everything else (`s_sound.cpp:527-534`). **A mod cannot set priority.** In practice: the player's own
sounds and UI sounds always win, and among world sounds the nearest win.

What happens to the victim (`oalsound.cpp:1581`, `s_sound.cpp:1331-1372`, `:1208-1233`): it is marked
evicted. A loop keeps its placeholder and is retried every tic. A one-shot that had not finished gets one
retry at the next update, starting at the offset where it would have been; if that fails it is forgotten.

**A looping sound never gives up.** A loop that is blocked by `$limit` or by the source limit stays in the
logical list and restarts when it can (`s_sound.cpp:597-602`, `:646-707`). Many far-away loops cost list
entries and a retry each tic, but no source.

### 7.6 The OpenAL the Quest build uses

Read from the wrapper tree. Paths in this section are under
`QuestZDoom:Projects/Android/jni/SupportLibs/openal/` after the first full one.

| Fact | Evidence |
|---|---|
| It is an old OpenAL Soft built from source as the shared module `openal`; its version string is `1.1 ALSOFT 1` | `QuestZDoom:Projects/Android/jni/SupportLibs/openal/Android.mk:24`, `:58`; `include/config.h:6`; `OpenAL32/alState.c:33` |
| Backends compiled: OpenSL ES, an Android backend, loopback and null. OpenSL is first in the list and the first backend that initialises is used | `Android.mk:40-43`; `include/config.h:10`, `:16`; `Alc/ALc.c:76-79`, `:684-695` |
| Output is fixed at 44100 Hz, stereo, 16-bit, whatever `snd_samplerate` asks | `Alc/backends/opensl.c:279-281` |
| Device extensions: `ALC_EXT_EFX` yes. `ALC_SOFT_HRTF`, `ALC_SOFT_pause_device` and `ALC_SOFT_output_limiter` no | `Alc/ALc.c:346-349`; the engine tests them at `oalsound.cpp:597-601` |
| Source extensions: `AL_EXT_source_distance_model` and `AL_SOFT_loop_points` yes. `AL_EXT_SOURCE_RADIUS`, `AL_SOFT_source_spatialize`, `AL_SOFT_source_resampler` no | `Alc/ALc.c:376-381`; the engine tests them at `oalsound.cpp:672-678` |
| EFX reverb is compiled in, including the EAX reverb type and the low-pass filter the engine uses | `Android.mk:32`; `OpenAL32/alEffect.c:1202`, `:1239`; `OpenAL32/alFilter.c:158` |
| HRTF code is compiled in but is off unless a config file sets `hrtf` | `Android.mk:37`; `Alc/ALc.c:1251-1252` |
| Up to 256 sources, 4 auxiliary sends | `Alc/ALc.c:2481-2483`; `OpenAL32/Include/alSource.h:4` |
| Default resampler is linear | `OpenAL32/alSource.c:36` |
| The engine pauses and resumes the OpenSL player itself when the app goes inactive | `oalsound.cpp:1640-1671`; `Alc/backends/opensl.c:450-464` |

**What this settles for a mod on Quest.**

- **Reverb works if the player switches `snd_efx` on** (§10). The library is not the obstacle.
- **Linear rolloff uses OpenAL's own linear model** (`oalsound.cpp:1411-1418`); Doom and custom curves
  stay on the engine's manual path.
- **Area sounds get no radius.** The 32-unit source radius for sector sounds is only set when
  `AL_EXT_SOURCE_RADIUS` exists (`oalsound.cpp:1468-1469`). On Quest a sector sound is a point at the
  nearest edge.
- **Loop points inside sound files work** (§3).
- **No HRTF, no output limiter.** By reasoning, not by test: many loud sounds at once can clip, so keep
  `$volume` values modest.

**Does the wrapper's native layer touch audio? No.** A search for `audio`, `sound`, `music`, `OpenSL`,
`openal` and `alsoft` over `QuestZDoom:Projects/Android/jni/QzDoom/` finds nothing. The Java launcher
does three audio-related things, all at install time: it creates a `soundfonts` folder
(`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:277`), copies `qzdoom.sf2` into it (`:295`)
and copies two FM banks into `fm_banks` (`:296-297`). Its only environment variable is `OPENXR_HMD`
(`:64`). The manifest asks for `MODIFY_AUDIO_SETTINGS` (`QuestZDoom:Projects/Android/AndroidManifest.xml:15`).
The stock command line passes no sound cvar (`QuestZDoom:assets/commandline.txt:1`).

---

## 8. The listener, and where it is in VR

**What the code does.** Once per game loop the engine calls `S_UpdateSounds` with the console player's
`camera` actor (`src/d_net.cpp:2039`, `src/d_main.cpp:1306`). `S_SetListener` then copies
(`s_doomsound.cpp:773-801`):

- `listener.angle` = the actor's `Angles.Yaw` (`:778`);
- `listener.position` = the actor's `SoundPos()`, which is its `X, Z, Y` origin
  (`:785`, `src/playsim/actor.h:1482-1487`);
- `listener.velocity` = zero (`:784`);
- `listener.underwater` = `waterlevel == 3` (`:786`);
- `listener.Environment` = the reverb of the actor's sector zone (`:788`).

The backend turns the angle into a forward vector in the horizontal plane and a fixed up vector
(`oalsound.cpp:1754-1763`).

**What that means in VR, as far as this source shows:**

| Question | Answer | Evidence |
|---|---|---|
| Is the listener at the head? | **No.** It is at the camera actor's origin: the player pawn's XY and its feet Z. | `s_doomsound.cpp:785`, `actor.h:1482-1487`. The sound code never reads `HmdPosition` or any VR variable: `grep -rn 'HmdPosition\|hmdPosition\|IsVR\|vr_' src/sound src/common/audio` finds nothing. |
| Does head yaw turn the listener? | **Yes, through the pawn.** The OpenXR mode feeds each frame's head-yaw change into the view-angle input (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:702-717`), which turns the pawn, and the listener reads the pawn's yaw. | `hw_openxrdevice.cpp:715`, `s_doomsound.cpp:778` |
| Do head pitch and roll reach the listener? | **No.** The up vector is constant and the forward vector has no vertical part. | `oalsound.cpp:1754-1761` |
| Does leaning or walking in the room move the listener? | **Yes, horizontally.** Every rendered frame the OpenXR mode pushes the pawn by the head's horizontal movement since the last frame, through the normal collision move, and the listener reads the pawn. Head height does not reach it (the pawn's Z is put back). In a netgame the pawn is restored before each real tic, so only frames drawn without prediction keep the move (report `22_NETPLAY_SYNC` §7.3-7.4). | `hw_openxrdevice.cpp:665-687`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:201-203`, `:214-217`; `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:212-215`; `s_doomsound.cpp:785`; `d_net.cpp:2017` |
| Does it matter that the listener is at the feet? | Actor sources are also at their feet (§7.1), so two actors on one floor are level with each other. A sound you place at **hand or head height** (`S_StartSoundAt(AttackPos, ...)`) is above the listener by that height, which only matters within a few units. | `s_doomsound.cpp:1059-1060` |

**Design consequences.**

- Tilting your head does not change what you hear. Sounds above and below are told apart only by the
  horizontal distance model, not by head pose.
- Listener yaw arrives through the 35 Hz playsim. By code reading, a fast head turn updates panning in
  tic steps, not per frame. Confirm on device ("Not settled" 5).
- With a camera other than the player (`player.camera`), the listener moves to that camera
  (`d_net.cpp:2039`). A mod that sets a remote camera moves the ears with it.

---

## 9. Sound sequences, sectors and polyobjects

**What it does.** SNDSEQ defines small sound programs: play, wait, loop, change volume, branch. The engine
runs them for doors, platforms and polyobjects, and a script can start one on an actor or a sector.

**Keywords** (`s_sndseq.cpp:230-254`, parsed at `:660-787`; re-run `grep -n 'SS_STRING_' src/sound/s_sndseq.cpp`):

| Keyword | Meaning | Line |
|---|---|---|
| `:Name` ... `end` | A sequence | `:599-630`, `:761-764` |
| `[Name` ... `]` | A selector: lines of `<mode number> <sequence name>`, or `door`/`platform`/`environment` assignments | `:634-658` |
| `play <sound>` | Start a sound | `:668-671` |
| `playuntildone <sound>` | Start and wait until it ends | `:662-666` |
| `playtime <sound> <tics>` | Start and wait | `:673-678` |
| `playrepeat <sound>` | Loop the sound, restart when needed | `:680-683` |
| `playloop <sound> <tics>` | Replay every N tics | `:685-690` |
| `delay <tics>`, `delayonce <tics>`, `delayrand <min> <max>` | Wait | `:692-709` |
| `volume <0..100>`, `volumerel <n>`, `volumerand <min> <max>` | Volume | `:711-727` |
| `attenuation <number \| none \| normal \| idle \| static \| surround>` | Attenuation | `:740-751`, names at `:262-269` |
| `stopsound <sound>` | Sound played when the sequence is stopped | `:729-733` |
| `nostopcutoff` | Do not cut the current sound on stop | `:735-738` |
| `randomsequence` | Pick one of the child sequences added with `AddChoice` | `:753-755` |
| `restart` | Jump to the start | `:757-759` |
| `door <n>`, `platform <n>`, `environment <n>` | Bind the sequence to a numeric id of that type | `:766-776` |
| `slot <name>` | Slot name for `SoundSequenceSlot` things | `:778-781` |

Up to 4096 ids per type (`src/sound/s_sndseq.h:8`). Redefining a name replaces it (`s_sndseq.cpp:609-613`).
All `SNDSEQ` lumps are read, plus the map's own (`s_sndseq.cpp:589`).

**Where each kind of node plays:**

| Node | Sound call | Line |
|---|---|---|
| Actor | On the actor, `CHAN_BODY` | `s_sndseq.cpp:124-127` |
| Polyobject | On the polyobject, `CHAN_BODY` | `s_sndseq.cpp:154` |
| Sector | On the sector with `CHANF_AREA`, slot = the `chan` you gave | `s_sndseq.cpp:183` |

**Minimal example:**

```
// SNDSEQ
:RSGeneratorHum
    playrepeat  rs/laser
    volume      40
    attenuation static
    stopsound   rs/hit
end
```

```
// ZScript: make a whole sector hum from its floor, then stop it
Sector s = CurSector;
s.StartSoundSequence(CHAN_WEAPON, 'RSGeneratorHum', 0);   // 1 = floor for sector sequences
// ... later
s.StopSoundSequence(CHAN_WEAPON);
```

**Sector sound from script: sequences only.** ZScript has no "play this sound on this sector" call
(§2.3). The sequence route gives the area behaviour: inside the sector the sound is on top of you, outside
it comes from the nearest edge (`s_doomsound.cpp:939-962`). One line of SNDSEQ with `play` is enough to
play a single sound that way.

**Polyobject sound from script: ACS only.** The engine starts polyobject sequences itself for moving
polyobjects, and ACS `SoundSequenceOnPolyobj` does it by number (`p_acs.cpp:5749-5758`). No ZScript
function takes a polyobject. Workaround: an actor that you keep at the polyobject's position.

**Sequences are thinkers and are saved** (`s_sndseq.cpp:310-387`). `Level.sndseqtotalctrl`
(MAPINFO `noautosequences`) is exposed read-only (`doombase.zs:462`).

---

## 10. Reverb

**What exists.** A reverb "environment" is a named set of EAX-style numbers with a two-byte id.
26 are built in (`src/common/audio/sound/s_environment.cpp:462-468`) and `wadsrc/static/reverbs.txt`
ships more (86 quoted names in that file). A mod adds its own in a `REVERBS` lump
(`s_reverbedit.cpp:542-547`).

**REVERBS syntax** (`s_environment.cpp:530-630`): `"Name" id1 id2 { field value ... }`. The fields, with
the parser's clamp ranges, are the table at `s_environment.cpp:42-80`; their names are at `:85-126`:
`Environment` (0-25, required, `:577-580`), `EnvironmentSize`, `EnvironmentDiffusion`, `Room`, `RoomHF`,
`RoomLF`, `DecayTime`, `DecayHFRatio`, `DecayLFRatio`, `Reflections`, `ReflectionsDelay`,
`ReflectionsPanX/Y/Z`, `Reverb`, `ReverbDelay`, `ReverbPanX/Y/Z`, `EchoTime`, `EchoDepth`,
`ModulationTime`, `ModulationDepth`, `AirAbsorptionHF`, `HFReference`, `LFReference`,
`RoomRolloffFactor`, `Diffusion`, `Density`, and the booleans `bReflectionsScale`,
`bReflectionsDelayScale`, `bDecayTimeScale`, `bDecayHFLimit`, `bReverbScale`, `bReverbDelayScale`,
`bEchoTimeScale`, `bModulationTimeScale`. Fields you leave out come from the built-in preset named by
`Environment` (`:584-600`). A built-in id cannot be replaced (`:512-520`).

**How a reverb is chosen.** The map is split into zones at load: sectors joined by two-sided lines belong
to one zone unless the line has the zone-boundary flag (`src/maploader/maploader.cpp:363-412`,
`src/doomdata.h:164`). Every zone starts with the map's `defaultenvironment` (`maploader.cpp:404-412`).
The reverb you hear is the one of the **listener's** zone (`s_doomsound.cpp:788`), applied to every sound
except `CHANF_UI` ones (`oalsound.cpp:1478-1491`, `s_sound.cpp:581`). **One reverb at a time, for all
sounds.** A sound in a cave heard from outside gets the outside reverb.

**Runtime control.** `Sector.SetEnvironment("Name")` or `SetEnvironmentID((id1 << 8) | id2)` changes the
reverb of that sector's **whole zone** (`vmthunks.cpp:1042-1066`). The stock `SoundEnvironment` thing does
exactly that (`wadsrc/static/zscript/actors/shared/soundenvironment.zs:24`). Zone reverbs are saved
(`src/p_saveg.cpp:1015`, `:555-562`).

```
// REVERBS
"RS Reactor" 200 1
{
    Environment 10          // start from the Hangar preset
    DecayTime   6.5
    Reverb      200
}
```

```
// ZScript, in the boss actor: its whole zone turns into a reactor when the fight starts
CurSector.SetEnvironment("RS Reactor");
```

**The gate.** The whole effect chain is created only when `snd_efx` is true **and** the OpenAL library
reports EFX (`oalsound.cpp:768`). The Quest library does report it and has the reverb compiled in (§7.6),
so on Quest the only gate is the cvar. `snd_efx` defaults to false (`oalsound.cpp:61`) and is read when the
sound system starts. With it off, every reverb call above still runs and does nothing audible. **A mod
must not depend on reverb being heard.**

**Underwater.** When the listener's `waterlevel` is 3, every non-UI sound's pitch is multiplied by 0.794
(`oalsound.cpp:527`, `:1791`, `:1822-1829`). That part needs no EFX. With EFX and `snd_waterreverb`, the
"Underwater" reverb and a low-pass are added (`oalsound.cpp:1797-1806`). The comment at `:1790` warns that
entering or leaving water resets pitch variations on playing sounds.

---

## 11. Music

### 11.1 `S_ChangeMusic(name, order, looping, force)`

Source reading of `music.cpp:689-820` and the name lookup at `s_doomsound.cpp:118-176`:

1. Returns false at once when music is disabled (`music.cpp:691`).
2. If a console playlist is active and `force` is false, it does nothing and returns true
   (`music.cpp:693-696`). `force` has no other use.
3. Name lookup: `"*"` means the current level's music and order (`s_doomsound.cpp:121-126`); a leading
   `/` is dropped (`:149`); `$NAME` goes through the LANGUAGE table and gets a `D_` prefix (`:151-162`);
   then `$musicalias` (`:165-174`).
4. An empty name stops the music and returns true (`music.cpp:705-711`).
5. **Same song, same loop flag:** it is not restarted. If `order` differs it switches sub-song in place
   (`music.cpp:714-724`); if the song had ended it starts again (`:726-733`).
6. Otherwise the lump is found: full path first, then a short name in the `music/` namespace
   (`s_doomsound.cpp:186-191`, `filesystem.cpp:146`). A path that exists on disk is opened as a file
   (`music.cpp:113`, `:130`).
7. The old song is stopped and closed (`music.cpp:753`, `:889-905`).
8. If `snd_musicvolume` is 0 or music is off, the name is only remembered (`music.cpp:756-763`).
9. The bytes go to ZMusic (`music.cpp:793`), with this song's `$mididevice`, `$modplayer` and
   `$musicvolume` (`:773-786`).
10. Playback starts at sub-song `order` with the loop flag (`music.cpp:807`, `:288-311`).

`order` is the sub-song or module order: it is passed straight to ZMusic. For a plain audio file it has no
use. It is **not** a time offset.

`looping = false` plays once. When the song ends the engine stops it (`music.cpp:360-371`), and
`musplaying.name` becomes empty (`music.cpp:905`; the move empties the source string, `src/common/utility/zstring.cpp:220-228`). A script can poll that to chain tracks:

```
class RSJukebox : EventHandler
{
    int step;
    override void WorldTick()
    {
        if (step == 0) { S_ChangeMusic("music/rs_intro.ogg", 0, false); step = 1; }
        else if (step == 1 && musplaying.name == "")
        {
            S_ChangeMusic("music/rs_loop.ogg", 0, true);
            step = 2;
        }
    }
}
```

`musplaying` is local audio state. With music volume at 0 the name is recorded and never clears
(`music.cpp:756-763`), so this handler then waits forever at step 1; that is harmless here because `step`
drives nothing but music. Keep it that way (§13).

By code reading there is a gap between the two files: the end is noticed on a music update
(`music.cpp:351-374`) and the next file is then opened and decoded from scratch. For a seamless
intro-then-loop, put loop tags in one file instead. The Quest ZMusic reads them and loops between them
(`ZMusic:source/streamsources/music_libsndfile.cpp:413-420`, `:537-563`), but only from FLAC and Ogg
files (`:385-394`). By its build files the Quest libsndfile has both (§11.5); not played on a device.

### 11.2 Volume

`SetMusicVolume(v)` sets a relative factor, clamped to 0..2 (`i_music.cpp:268-272`), multiplied with the
player's `snd_musicvolume` and master volume and clamped to 1 at the output (`i_music.cpp:85`).
A script can fade music by calling it every tic.

**It is not saved.** The ZScript function calls the low-level setter directly
(`vmthunks_actors.cpp:105-111`). The value a save game stores is `Level.MusicVolume`
(`p_saveg.cpp:578-592`), which only the ACS `SetMusicVolume` writes (`g_level.cpp:2354-2358`,
`p_acs.cpp:6572-6574`). After a load, music volume is back at the saved level value. Re-apply yours from
your own saved variable. **A level change also resets it to 1** (`g_level.cpp:781`, `:1873`,
`src/p_setup.cpp:432`); re-apply it at the start of each map.

### 11.3 What else changes the music

| Source | Line |
|---|---|
| Level start: MAPINFO `music` | `g_level.cpp:2468-2471` |
| Intermission: `mapintermusic`, then `intermusic`, then GAMEINFO `intermissionMusic` | `g_level.cpp:2330-2339` |
| Intermission script `music` actions | `src/intermission/intermission.cpp:155`, `:210-214` |
| `MusicChanger` things and the MUSINFO lump, only for the console player | `p_user.cpp:1180-1205` |
| A `DEM_MUSICCHANGE` net command. Only the receiver was found (`grep -rn DEM_MUSICCHANGE src`); no sender in this tree | `d_net.cpp:2254-2256` |
| Loading a save: restores name and order, **always looping** (the loop flag is not stored) | `p_saveg.cpp:578-592` |
| Strife-style dialogue ducks and restores volume | `src/p_conversation.cpp:407`, `:658` |

### 11.4 No crossfade

**WALL.** There is one `mus_playing` handle (`music.cpp:714-717`, `:889-905`). Opening a song closes the
previous one first (`:753`). No second music stream is reachable from script; the custom stream API
(`music.cpp:174`) has no ZScript export. Its only caller is the movie player's own soundtrack
(`src/common/cutscenes/movieplayer.cpp:105`), which is a full-screen cutscene (report `30_GAME_FLOW`).

**Workarounds.**

- **Fade out, switch, fade in** with `SetMusicVolume` over some tics. One silent moment at the switch.
- **HACK, layered music as looped sounds.** Play stems as `CHANF_LOOPING` sounds at `ATTN_NONE` on one
  actor, on separate slots, and mix them with `A_SoundVolume`. Costs: one source each; **mono on Quest**
  (§7.4); effects volume instead of music volume; the stems are separate OpenAL sources started on
  different calls, so they are not sample-locked (confirm drift on device); each stem is fully decoded
  into memory at load. Add `CHANF_NOPAUSE` if they should survive menus.

### 11.5 Formats, and PC against Quest

The engine side is identical on both: it passes the file to `ZMusic_OpenSong` (`music.cpp:793`) and
forwards the config cvars for ADL, FluidSynth, OPL, OPN, GUS, Timidity, WildMidi, GME and the module
players (`src/common/audio/music/music_config.cpp:68-508`). The SNDINFO device names in §2.1 are the
families the engine can ask for.

**What actually plays is decided inside the ZMusic library.**

- PC: found with `find_package(ZMusic)` (`src/CMakeLists.txt:336-338`) or a prebuilt DLL on Windows
  (`src/CMakeLists.txt:343-355`). What it contains depends on that build.
- Quest: built from source as the shared module `zmusic` (`ZMusic:source/Android_zmusic.mk:8`, `:70`).
  The `-DADLMIDI_...` and `-DOPNMIDI_...` flags at `mobile/Android_src.mk:9`, `:17-18` apply to the engine
  module's own compile, not to that library.

**What the Quest ZMusic contains.**

| Part | In the Quest build? | Evidence |
|---|---|---|
| MIDI file types: MUS, standard MIDI, RIFF MIDS, HMI, XMI | yes | `ZMusic:source/midisources/midisource.cpp:425-463`; sources at `ZMusic:source/Android_zmusic.mk:44-48` |
| MIDI synths: FluidSynth, libADL, libOPN, OPL emulation, GUS emulation, Timidity++, WildMidi | all seven compiled in | `ZMusic:source/zmusic/zmusic_internal.h:19-26` (the full set is on unless `ZMUSIC_LITE` is defined, and the makefile does not define it, `Android_zmusic.mk:10`); device list `ZMusic:source/zmusic/configuration.cpp:191-211`; libraries linked at `Android_zmusic.mk:66` |
| System MIDI output | no | `HAVE_SYSTEM_MIDI` is not defined (`Android_zmusic.mk:10`); `standard` is remapped (`ZMusic:source/zmusic/zmusic.cpp:219-223`) |
| MP3 (MPEG layers 1 to 3) | yes, through mpg123 | `Android_zmusic.mk:10`, `:60`; `QuestZDoom:Projects/Android/jni/SupportLibs/libmpg123/Android.mk:19` |
| libsndfile streams: WAV, FLAC, Ogg Vorbis | yes by the build files (the library's `.c` files are not in the checkout). libsndfile 1.0.25 is built as the static module `sndfile` with `-DHAVE_EXTERNAL_LIBS`; its source list has `wav.c`, `flac.c`, `ogg.c`, `ogg_vorbis.c` and the libogg and libvorbis sources; it links the static `flac` module, which is on the build's include list. No Opus or MPEG source is in that list | `Android_zmusic.mk:10`, `:51`, `:66`; `QuestZDoom:Projects/Android/jni/SupportLibs/libsndfile-android/jni/Android.mk:8`, `:12`, `:14-20`, `:25-26`, `:39`, `:44`; `QuestZDoom:Projects/Android/jni/SupportLibs/libsndfile-android/jni/config.h:44`, `:213`; `QuestZDoom:Projects/Android/jni/SupportLibs/android_external_flac/libFLAC/Android.mk:5`, `:21`; `QuestZDoom:Projects/Android/jni/Android.mk:8-9` |
| Modules (MOD, XM, IT, S3M and relatives): libxmp and DUMB | yes, both | `Android_zmusic.mk:49`, `:54`; `ZMusic:source/zmusic/zmusic.cpp:259-281` |
| Game-console music: AY, GBS, GYM, HES, KSS, NSF, NSFE, SAP, SPC, VGM | yes | `ZMusic:source/Android_gme.mk:26-55`; `zmusic.cpp:254-258` |
| Raw OPL captures, CD-XA audio | yes | `zmusic.cpp:236-252`; `Android_zmusic.mk:53` |
| gzip-compressed songs | yes | `zmusic.cpp:171` |

**Detection order** (`ZMusic:source/zmusic/zmusic.cpp:196-286`): a MIDI family header first, then CDDA,
raw OPL, XA, game-music headers, modules, and last the libsndfile/mpg123 decoder. Detection is by file
content, never by extension.

**MIDI on a stock Quest install plays through FluidSynth.** The engine's default device is -5
(`src/common/audio/music/music_midi_base.cpp:44`), which ZMusic maps to FluidSynth
(`ZMusic:source/musicformats/music_midi.cpp:233`). FluidSynth needs a soundfont and fails without one
(`ZMusic:source/mididevices/music_fluidsynth_mididevice.cpp:149`). The default patch set name is `qzdoom`
(`src/common/audio/music/music_config.cpp:119`, `src/version.h:115`), the engine falls back to
`$PROGDIR/soundfonts/qzdoom.sf2` (`src/common/audio/music/i_soundfont.cpp:441`), and the launcher puts
exactly that file there (§7.6). If a synth cannot start, ZMusic tries the others in a fixed order:
FluidSynth, Timidity++, WildMidi, GUS, libADL, libOPN, OPL (`music_midi.cpp:318-327`).

**For a mod:**

- **MIDI and MUS are safe on Quest**, at the cost of a software synth. `$mididevice` can pick `adl`,
  `opn` or `opl` for an FM sound; the FM banks are installed. `timidity`, `gus` and `wildmidi` need
  patch or config files this report did not trace.
- **MP3 is proven by decoder source that was read.** Loop tags are not read from MP3
  (`music_libsndfile.cpp:385-394`), so an MP3 loops whole.
- **OGG Vorbis and FLAC, with loop tags, are built in by the build files** (table above). That is one step
  weaker than MP3: libsndfile's own `.c` files were not read. Play one file on the headset before
  committing a soundtrack ("Not settled" 1). Ogg Opus is not in the build.
- **Modules** are the cheapest way to get long, loopable, sub-song music: `order` in `S_ChangeMusic` is
  the start order (§11.1). `$modplayer` picks the player per song (§2.1).

---

## 12. Voices and intermission

- **Strife voices.** Lumps in the Strife voices namespace are registered as `svox/<lumpname>`
  (`s_advsound.cpp:610-612`, `:1167-1172`).
- **Dialogue.** A conversation node's `SpeakerVoice` plays on the speaking actor, `CHAN_VOICE`,
  `CHANF_NOPAUSE` (`src/p_conversation.cpp:400`), and is stopped when the dialogue ends
  (`p_conversation.cpp:631`). The field is visible to the conversation menu
  (`wadsrc/static/zscript/ui/menu/conversationmenu.zs:43`).
- **Outside dialogue there is no voice system.** A voice line is a sound. Use `$singular` or one fixed
  slot so lines do not overlap, and `S_GetLength` to time subtitles.
- **Intermission music.** See §11.3. `Level.SetInterMusic(nextmap)` is callable from ZScript
  (`doombase.zs:497`). The status screen can ask `IsUsingMusic()`
  (`wadsrc/static/zscript/ui/statscreen/statscreen.zs:9`, native `src/wi_stuff.cpp:1152`).
- **Cutscene audio.** `MoviePlayer.Create` takes a sound list
  (`wadsrc/static/zscript/engine/screenjob.zs:210`). That belongs to report `30_GAME_FLOW`.

```
// one voice line at a time, with a timed subtitle
void RSSay(Actor who, Sound voice, String text)
{
    who.A_StartSound(voice, CHAN_VOICE, CHANF_DEFAULT, 1.0, ATTN_NONE);
    int tics = int(S_GetLength(voice) * 35) + 10;
    // show `text` for `tics` tics in your HUD code
}
```

---

## 13. Netplay, save games, precache

**Netplay.**

- Sound calls made in play code run on every machine, and each machine plays them relative to its own
  listener. Nothing is sent.
- `CHANF_LOCAL` and the pickup logic use `CheckLocalView()` (`p_mobj.cpp:999`), which depends on
  `consoleplayer`. That is correct for audio. Do not let the result feed game state.
- Random list picks and random pitch use generators declared as `FCRandom`
  (`s_doomsound.cpp:1190`, `s_sound.cpp:64`), separate from the playsim's. Two machines may pick different
  variants; that cannot desync the game.
- `IsActorPlayingSound`, `S_GetLength` and `musplaying` describe the **local** audio state. A sound may be
  limited or evicted on one machine and not another. **Never branch gameplay on them in a netgame.** Time
  gameplay with tic counters.
- `S_ChangeMusic` from play code changes music on every machine. From `ui` code it changes it locally.

**Save games** (the whole topic is `23_SAVEGAMES`). Playing channels are saved with source, sound, volume, pitch, flags, slot, rolloff and
sample position (`s_doomsound.cpp:831-865`, `:879-899`), except `CHANF_UI`, `CHANF_TRANSIENT` and
forgettable ones (`s_sound.cpp:284-300`). On load they are restored as evicted and restarted two tics
later (`s_doomsound.cpp:900-923`). Music name and order are saved; loop flag and ZScript-set volume are
not (§11.2, §11.3). Sound sequences and zone reverbs are saved (§9, §10).

**Precache.** At level start the engine calls `MarkPrecacheSounds` on every spawned actor, adds GAMEINFO
`precachesounds` and MAPINFO `PrecacheSounds`, and loads what was marked (`s_doomsound.cpp:329-358`).
The base `Actor.MarkPrecacheSounds` marks the twelve property sounds (`actor.zs:487-501`). A sound that
only appears as a string in `A_StartSound` is **not** precached and loads on first play. Fix:

```
class RSDrone : Actor
{
    override void MarkPrecacheSounds()
    {
        Super.MarkPrecacheSounds();
        MarkSound("rs/laser");
        MarkSound("rs/hit");     // a $random header: every entry is loaded
    }
}
```

Marking an alias loads its target, and marking a `$random` header loads every entry
(`s_sound.cpp:168-186`, `:1593-1604`). Player sounds are skipped here and handled by
`MarkPlayerSounds` (`s_doomsound.cpp:448-451`).

This covers actors that exist at level start. For things spawned later, list the sounds in MAPINFO
`PrecacheSounds` or GAMEINFO `precachesounds`.

**Unmarked sounds are unloaded at every level start** (`s_sound.cpp:155-158`), unless they are playing
at that moment (`:141-144`). So an unprecached sound hitches on its first play in every map, not once
per session.

---

## 14. Quest standalone cost (from the code, not measured)

| Thing | Cost | Why |
|---|---|---|
| Starting a sound | S | One scan of the channel list for the limit check (`s_sound.cpp:826-851`) and one for the slot (`:545-562`), then a handful of OpenAL calls (`oalsound.cpp:1380-1540`). |
| First play of an unprecached sound, in each map (§13) | **M-L hitch** | File read, decode, mono mix and upload on the game thread (`s_sound.cpp:715-787`, `oalsound.cpp:1105-1233`). Also a linear scan of all sound definitions for a shared lump (`s_sound.cpp:729-742`). |
| Each playing 3D sound, per tic | S | Position update and, for Doom-curve sounds, one rolloff evaluation (`s_sound.cpp:1258-1273`, `oalsound.cpp:1713-1742`). |
| Each evicted loop, per tic | S | A restart attempt (`s_sound.cpp:1279-1283`, `:646-707`). |
| Memory | Sounds are held fully decoded as PCM (`oalsound.cpp:1208-1210`). | A long compressed file used as a sound effect is large in RAM. Mono on Quest halves stereo files. Use music for long tracks. |
| Mixing | S per source, not measured | Software mixer in the `openal` module: linear resampling and stereo panning per source, no HRTF on a stock install (§7.6). With the default `snd_channels` at most 128 sources are mixed (§7.5). |
| Music | S for MP3 and modules, M for MIDI; not measured | MIDI runs FluidSynth with a soundfont on the CPU (§11.5); its voice count follows `fluid_voices`, default 128 (`src/common/audio/music/music_config.cpp:148`). A streamed file is one decoder. |
| Reverb | Off unless the player enables `snd_efx`; then one software EAX reverb on one send for all sources, not measured | §10, §7.6 |

Source count on Quest: 128 with the default `snd_channels`, 256 at most (§7.5).

---

## The walls (what needs an engine change)

| Wall | Missing piece | Best stock workaround |
|---|---|---|
| Per-sound DSP: a filter, echo or distortion on one sound | The only filters are the two shared reverb-path low-passes, set for all sources at once (`oalsound.cpp:824-828`, `:1478-1491`). No ZScript call sets a filter or effect on a channel (§2.3). | Bake the effect into a second file and pick it with a `$random`/alias or a different name. Use `A_SoundPitch` for motion. |
| Reverb on some sounds only, or two reverbs at once | One effect slot, loaded from the listener's zone (`oalsound.cpp:1772-1787`). The only opt-out is `CHANF_UI`, which also changes pause and save behaviour (`s_sound.cpp:580-581`). | Baked reverb in the file. |
| Occlusion by walls or doors | No geometry test in `CalcPosVel` (`s_doomsound.cpp:1012-1117`). | Script it: lower `A_SoundVolume` when `CheckSight` to the player fails. |
| Doppler | Doppler factor is set to 0 on every source (`oalsound.cpp:1301`, `:1467`), and listener velocity is zero (`s_doomsound.cpp:784`). | `A_SoundPitch` from the closing speed you compute. |
| Runtime-generated audio | Sounds come only from lumps (`s_sound.cpp:746`); the stream API (`music.cpp:174-186`) has no ZScript export. | Pre-render variants; build tones from short looped samples with `A_SoundPitch`. |
| Reading the playback position of a sound | `GetPosition` exists only in C++ (`src/common/audio/sound/i_sound.h:136`, `oalsound.cpp:1602-1611`); `grep -rn GetPosition wadsrc/static/zscript` finds nothing. | Count tics from the moment you started it; `S_GetLength` gives the total. |
| Music position, seeking, beat sync | `MusPlayingInfo` exposes name, order and loop only (`base.zs:263-269`). `S_ChangeMusic`'s `order` is a sub-song, not a time (`music.cpp:807`). | Count tics from `S_ChangeMusic`. Drift against the audio clock is not correctable. For tight sync, play the track as a sound started with `startTime`. |
| Crossfade or two music tracks | One music handle (`music.cpp:753`, `:889-905`). | §11.4. |
| Stopping one unsourced or point sound | No ZScript export of the unsourced stop (`s_sound.cpp:887-900`); only `StopAllSounds` (`vmnatives.cpp:1229-1238`). Exception, HACK, not run: `SendToCommunicator` stops unsourced `CHAN_VOICE` sounds (§5.4). | Play it on an actor instead (a dummy `+NOSECTOR +NOBLOCKMAP` actor at the spot). |
| Moving a point sound | A point sound stores a fixed position (`s_sound.cpp:625-628`). | Same dummy actor; move the actor. |
| Setting sound priority | Priority is 80 or 0 by source type (`s_sound.cpp:527-534`); no parameter. | Play must-hear sounds unsourced (`S_StartSound`) or on the player. |
| Listener at the head, or with head pitch and roll | Listener is the camera actor's origin and yaw (`s_doomsound.cpp:778-785`), up vector fixed (`oalsound.cpp:1754-1761`). | None for orientation. For position, offsets of a metre do not matter at Doom distances. |
| Stereo sound effects on Quest | Forced mono in the mobile build for every file that goes through the decoder (`oalsound.cpp:1107-1108`, `:1175-1202`). Not a wall for Creative VOC files by code reading (§7.4, "Not settled" 10). | Put stereo content in the music track. HACK, not run: a stereo PCM VOC file for unpositioned sounds. |
| Volume above 1 | Clamp at `s_sound.cpp:438`; max gain at `oalsound.cpp:1473`. | Master the file louder; lower other sounds with `$volume`. |
| Haptics from audio | No haptic call anywhere in the sound code: `grep -rn -i 'haptic\|vibrat\|rumble' src/sound src/common/audio` finds nothing. | Trigger haptics from the same script event that starts the sound, through the back doors in `99_OVERLOOKED` §1a. |
| Sound on a polyobject from ZScript | No ZScript function takes a polyobject (§2.3); the native overload is only reached by sequences (`s_sndseq.cpp:154`) and ACS (`p_acs.cpp:5749-5758`). | ACS `SoundSequenceOnPolyobj`, or a follower actor. |
| A single sound (not a sequence) on a sector from ZScript | The sector overload of `S_Sound` (`s_doomsound.cpp:585-589`) has no ZScript export. | A one-line SNDSEQ sequence (§9). |
| `System.PlayMusic` | Native exists (`vmnatives.cpp:1245`), no ZScript declaration. | `S_ChangeMusic(name, order, looping, true)` does the same (`vmnatives.cpp:1240-1243`). |

---

## Not settled

| # | Question | Why the source does not settle it | What would settle it |
|---|---|---|---|
| 1 | Whether OGG Vorbis, FLAC and WAV really play on Quest | **Settled from the build files, as far as they go:** the Quest libsndfile (1.0.25) compiles `wav.c`, `flac.c`, `ogg.c`, `ogg_vorbis.c`, libogg and libvorbis with `HAVE_EXTERNAL_LIBS` and links `flac` (`QuestZDoom:Projects/Android/jni/SupportLibs/libsndfile-android/jni/Android.mk:8`, `:14-20`, `:25-26`, `:39`, `:44`; `QuestZDoom:Projects/Android/jni/SupportLibs/libsndfile-android/jni/config.h:44`), and ZMusic tries libsndfile first (`ZMusic:source/decoder/sounddecoder.cpp:45-52`). Left open: libsndfile's `.c` files are not in the checkout, so what `HAVE_EXTERNAL_LIBS` gates inside them was not read; and nothing was played | On device: one OGG, one FLAC and one WAV played with `S_ChangeMusic` and as a sound, one of them with loop tags |
| 2 | Whether reverb is audible and affordable on Quest once `snd_efx` is on | Settled from source: the library has EFX, EAX reverb, the low-pass filter, per-source distance models and loop points; it has no HRTF extension, no source radius and no output limiter (§7.6). What is left is listening and cost | On device: set `snd_efx` on, restart sound with `snd_reset` (`s_doomsound.cpp:1435`), listen in a zone with a strong reverb and watch frame time |
| 3 | Whether an OpenAL config file exists on a given headset | Settled from source for a stock install: 256 sources in the library, 128 used with the default `snd_channels` (§7.5). The library would read `sources`, `hrtf` and other keys from `/etc/openal/alsoft.conf`, `$HOME/.alsoftrc` or `$ALSOFT_CONF` (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/alcConfig.c:230-249`). The launcher ships none; what `$HOME` is inside the app process is a device fact | On device: `stat sound` (`s_sound.cpp:1874`) shows the source total |
| 4 | Whether room-scale head movement moves the player pawn, and so the listener | **Settled by the checker from source: yes, horizontally** (§8). The renderer moves the pawn by the head's per-frame horizontal displacement (`hw_openxrdevice.cpp:665-687`, values from `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:212-215`). Not heard | On device, if wanted: lean toward a quiet `ATTN_STATIC` source and listen for a level change |
| 5 | Whether listener yaw updates feel stepped at 35 Hz on fast head turns | The listener is set after the tic loop (`d_net.cpp:2039`) from the pawn's yaw, which is driven through input (`hw_openxrdevice.cpp:715`) | On device: a looping point source, fast head shakes, listen for zipper noise |
| 6 | Whether an evicted one-shot's single retry is audible as a late fragment | Logic at `s_sound.cpp:1208-1233` and `oalsound.cpp:1497-1516` read, not heard | On device: exceed the source limit with long one-shots |
| 7 | Whether slots above 7 are safe with `A_StartSound` | No mask in the thunk (`vmthunks_actors.cpp:228-250`), but `IsChannelUsed` shifts `1 << channel` (`s_sound.cpp:1125-1130`), which is undefined from 32 up | Keep to 0-7. A test with slot 40 on device would show the practical result |
| 8 | Whether looped-sound music stems drift apart | Each is a separate OpenAL source started by a separate call | On device: two click-track stems for ten minutes |
| 9 | What `$replaygain` and unknown `$` words do to the tokens after them | **Settled by the checker from source:** `MatchString` returns -1 for no match (`src/common/engine/sc_man.cpp:889-906`) and the `switch` has no case for -1 or for `$replaygain` (`s_advsound.cpp:678-1139`), so nothing consumes the arguments and the next loop pass reads them as a `name lump` mapping (`s_advsound.cpp:1141-1155`) | Nothing more to do; never use them |
| 10 | Whether a stereo Creative VOC sound effect really plays in stereo on Quest | The path is read, not heard: `LoadSoundVoc` to `LoadSoundRaw` with two channels and no mobile downmix (`i_sound.cpp:426-440`, `:490`, `oalsound.cpp:1050-1060`). The Quest OpenAL side is read too: a stereo buffer is mixed to front left and right with no distance or direction (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/OpenAL32/alSource.c:591-594`, `QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALu.c:64-70`). Not heard | On device: one hard-panned stereo PCM VOC played with `S_StartSound`, and the same lump at `ATTN_NORM` on an actor |
| 11 | Whether `SendToCommunicator` is usable to stop an unsourced `CHAN_VOICE` sound without visible side effects | Read at `p_lnspec.cpp:3238-3274`, not run | On device: a looped `S_StartSound(..., CHAN_VOICE, CHANF_LOOP)`, then `Level.ExecuteSpecial(174, pawn, null, false, 9999, 0, 99, 1)` on a pawn that holds a `Communicator` |
| 12 | Which MIDI synth a given headset really ends up on | By source a stock install uses FluidSynth with `qzdoom.sf2` (§11.5). If that file is missing or the player changed `snd_mididevice`, ZMusic falls back in a fixed order (`ZMusic:source/musicformats/music_midi.cpp:318-327`). `timidity`, `gus` and `wildmidi` need config or patch files that were not traced | On device: `snd_listmididevices` (`src/common/audio/music/music_midi_base.cpp:81`) and the console message printed when a fallback happens |

---

## Conflicts with other reports

None found on facts. One refinement:

- `23_SAVEGAMES.md:492` says music is saved as "name, order, volume". That is right for what the save
  holds (`p_saveg.cpp:578-592`). The refinement from this report: the saved volume is `Level.MusicVolume`,
  which the ZScript `SetMusicVolume` does **not** write (`vmthunks_actors.cpp:105-111` against
  `g_level.cpp:2354-2358`), and the loop flag is not saved at all. So a mod's own music volume and a
  non-looping song do not survive a load (§11.2, §11.3).

- `08_BOWS_OFFHAND.md:151` and the melee deep dive (`VR_MELEE_ON_QUESTZDOOM_2026-10-24.md:1498-1511`) give
  the same `CHAN_OFFWEAPON` value and the same psprite-only rewrite rule as §6 here.
- `10_TIME.md:284-285`, `:505` cite `S_StartSound` and `S_StartSoundAt` at the same lines as §2.3.
- `_BASELINE_FACTS.md` §4 (haptics not reachable directly) agrees with the last wall here.

One caution, not a contradiction: the melee deep dive's example at
`VR_MELEE_ON_QUESTZDOOM_2026-10-24.md:3947` plays a block sound on `CHAN_5` of the player. That is the
offhand weapon's slot (§6), so that sound and an offhand weapon sound cut each other. `CHAN_6` or
`CHANF_OVERLAP` avoids it.
