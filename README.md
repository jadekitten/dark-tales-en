# Dark Tales: From the Lost Soul (PS1) - English Translation Patch v1.1

English fan translation for **Dark Tales: From the Lost Soul** (PlayStation, Sammy, 1999, `SLPS-02316`), a horror game of three stories told on stage at a night club: *Cat & Mouse*, *Ghost Writer* and *Honeymoon*.

**This is an AI translation (AI + MTL).** The game is spoken from start to finish and has no Japanese subtitles, so the speech was written down by ear, by software, and then translated by an AI. No person has checked every line, so expect some mistakes, above all in shouted, whispered or very quiet lines.

## What's translated

- **All speech:** English subtitles for the three stories, about 1,690 lines. The original has no subtitles; this patch adds them to the game.
- **All videos:** English subtitles for the storyteller in the opening, the introduction to each story and the three closing videos.
- **Pictures:** newspaper headlines, notes, computer screens, books, signs, mini-game instructions, save and load messages and the few Japanese names in the staff credits, redrawn in English.

The Japanese voices are unchanged.

## New in v1.1

The speech was heard again by two more speech recognition programs, and every line where they disagreed was looked at again.

- About 30 short spoken lines that had no subtitle now have one.
- A few wrong lines were corrected.
- About 110 subtitles that came up at the wrong moment, mostly too early, now match the voice.

Some very quiet or noisy lines could not be checked this way, so a few subtitles may still be a little early.

## Codes

The makers' scene menu is still on the disc, and this patch gives it a button code.

| What | How |
|---|---|
| **Makers' scene menu, English version** | On the title menu, hold **L2 + R2** and press **Circle** on SELECT STORY. **Up / Down** choose the story, **Left / Right** the scene, **Circle** plays it, **Triangle** plays the ending video and credits. |
| **The same menu in the unpatched Japanese version** (GameShark / emulator cheat) | `80012164 0002`, then press **Circle** on SELECT STORY. Turn the code off to play normally. |

Jumping to a scene can skip things the story expects. Save first.

## What you need

Your own copy of the Japanese disc as one `.bin` file with both tracks in it:

| | Size in bytes | MD5 | SHA-1 |
|---|---|---|---|
| Japanese original | 703,534,944 | `54716fd52cfab9abff1f3bbd6545cf91` | `52e3b4cc1d865e7eebc8abbb803629098587243d` |
| After patching | 703,534,944 | `9501e67cb0f284e5d156a9f61133937e` | `71576f22e19f61833082957ce99f2fc04d622cbf` |

If your copy is a `.chd`, turn it into a `.bin` first with MAME's `chdman`:

```
chdman extractcd -i "Dark Tales - From the Lost Soul (Japan).chd" -o "Dark Tales (Japan).cue" -ob "Dark Tales (Japan).bin"
```

## How to patch

Keep your original file; the patch makes a new one. You need about 710 MB of free space.

- **With a window:** open [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases), choose the Japanese `.bin` as the original file and `DarkTales-EN-v1.1.xdelta` as the patch, then apply.
- **Command line:**
  ```
  xdelta3 -d -s "Dark Tales (Japan).bin" "DarkTales-EN-v1.1.xdelta" "Dark Tales - From the Lost Soul (English).bin"
  ```

Then put `Dark Tales - From the Lost Soul (English).cue` (included) next to the new `.bin` and open the `.cue`.

Start from the title screen rather than from an emulator save state made with the Japanese version: save states keep the old program.

## Tested, and not tested

Tested in one PlayStation emulator (the Beetle PSX core):

- every scene that has its own subtitled voice track (186 of them), each for its first 20 seconds or so: it starts, and the right line shows at the right time
- the videos, the staff credits, the newspapers, game over, and the save and load screens
- the mini-games start, and take random button presses without trouble
- the makers' scene menu

These were reached with the scene menu and test tools, not by playing up to them.

**Not tested:**

- the game played naturally from start to finish
- the later part of the longer scenes, watched on screen
- winning each mini-game
- the "TIME OVER" and "The disc cover is open." messages on screen
- a real PlayStation, and other emulators

## Left as it was

- A few props too small or too scribbled to read: one thin book spine, a red seal on a CD, and handwritten pages.
- Text that was already in English, with its original spelling.

## Credits

Unofficial and free. The game belongs to its owners. This patch contains no full copy of the game, and you need your own disc to use it. Please don't share the patched disc.
