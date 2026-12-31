# Shantae Dual 0.71

*Shantae* (Game Boy Color, USA) on two screens: the game on the main screen, and a companion page (the Link screen) on the
other. The Link screen shows a live map of where you are, your items and dances, what's left to find, every boss's health
and, if you want it, a hint for what to do next. The game itself runs in native widescreen: on a wide screen the level
carries on past the Game Boy's edges. Made for dual-screen handhelds first, but it works on a single screen too: there the
Link slides in over the game.

It's one application: the Game Boy Color emulator core gambatte with the Link screen built in.

![Shantae Dual, for the Game Boy Color game Shantae](social-preview.png)

## AI assisted?
- Feel free to skip if you feel strongly about the topic. Initial RAM mapping and code was done with assistance of
  Claude's `Opus 5.5` and `Opus 5.6` models, and `Qwen-3-Coding` was used for code review. Code is open source so feel
  free to human it up if you want to.

An unofficial fan project for Android. You need your own copy of the game: nothing from the game comes with the app.

## Design Philosophy
The goal of these projects is to take the most common complaints of a game and see if they can be mitigated through more information. Old reviews, internet forums, and videos are researched beforehand to see where extra information can help. We want something that feels less like it's tacked on and more like the actual game's systems expanded.

## What it does
**The game's picture**
- **Native widescreen (WIDE VIEW):** on a wide screen the level carries on past the edges of the old picture: at 16:9 you see
  256 Game Boy pixels across instead of 160. The enemies, rocks and gates out there are drawn too, and the enemies are already
  awake, so you see what's coming before you run into it. On at first.

  ![A run through the forest in widescreen, with WIDE VIEW switched off and on again](gifs/01-wide-view-on-and-off.gif)

- **Borders from the game (16:9 BORDERS):** the title, the menus and rooms of a single screen keep the Game Boy's shape. There
  the sides are tiled from what's on screen, so they change with the area, and with day and night.
- **Screen look (SCREEN LOOK):** an LCD grid, or a CRT with curved or flat glass, over the game, the Link screen and the
  menus at once. Off at first.
- **Picture options:** SHAPE (10:9 or STRETCH), INTEGER SCALE, COLORS (GBC LCD or VIVID), ALL SPRITES (sprites don't drop out
  when a row gets crowded) and SHOW FPS.

**The Link screen**
- **A map that follows you (MAP):** the place you're in, drawn from the game's own level data, with a white box round what a
  Game Boy's screen would show and a blinking dot for Shantae. Tap the map to switch between x1, x2 and ALL, and drag it to
  look around.

  ![The map follows Shantae into the next area, and a tap doubles its size](gifs/02-a-map-that-follows-you.gif)

- **What's left to collect:** heart holders, fireflies, baby squids and talismans are marked on the map, and go grey once you
  have them. The heart button beside the map counts what's left here.

  ![Shantae takes a heart holder: its mark on the map goes grey and the count drops](gifs/03-whats-left-to-collect.gif)

- **Every door and way out:** more buttons beside the map say where this place leads, what's behind each of a town's doors,
  how a cave's rooms fit together, and what lies west and east of each signpost.

  ![A town's doors listed by name, then where the town leads](gifs/04-every-door-and-way-out.gif)

- **Dusk and dawn:** next to the place's name is the time until dusk or dawn. Tap it for what the night brings: enemies with
  double health, fireflies, and where the Zombie Caravan is.

  ![Night falls in the game and on the map, and a tap on the timer says what it brings](gifs/05-dusk-falls-on-both-screens.gif)

- **Every boss has a bar:** in a boss fight, MAP shows the boss's health instead of the map. The other tabs keep a small bar.

  ![A boss's health drops on the Link screen with every hit](gifs/06-every-boss-has-a-bar.gif)

- **Tap an item to equip it (SHANTAE):** all twelve items and how many you have. Tap one to equip it without opening the
  game's menu. Your hearts, gems, stones and talismans are here too, and Shantae in the Fighter's Gear you've bought.

  ![A tap equips the Large Vial, another the Flash Bolt, and Shantae uses them](gifs/07-tap-an-item-to-equip-it.gif)

- **A shop helper:** in a shop, the item under the cursor with its price, how many you have and its whole description. In red,
  what the game doesn't tell you: how many more gems you need, that no more will fit, or that you already have that piece of
  gear.

  ![The cursor moves down a shop's list, and the Link screen shows each item with its price and warnings](gifs/08-the-shop-helper.gif)

- **Tap a dance and she dances it (DANCES):** press Select and the list of dances opens by itself, with the buttons for each
  one. Tap one you've learned, and Shantae performs it on the beat.

  ![A tap on MONKEY, and Shantae dances it and turns into the monkey](gifs/09-tap-a-dance-she-dances-it.gif)

- **Meet them, light them up (PROGRESS > MONSTERS):** fifty enemies, each lit up the first time you meet it. Tap one you
  haven't met for where to look.

  ![Two enemies light up in the list as Shantae meets them, and one she hasn't met says where to look](gifs/10-meet-them-light-them-up.gif)

- **A hint for the next step (PROGRESS > STORY):** which of the story's nine steps you're on, and a hint for it that stays
  hidden until you tap.

  ![Step 7 of the story's 9, and its hint shown with a tap](gifs/11-a-hint-for-the-next-step.gif)

- **How far you are (PROGRESS > ITEMS and STATS):** how much of the game is complete, hints for the treasure you're missing,
  and numbers such as your play time and the gems you've earned.
- **Quiet when it should be:** on the title, in scenes, in talk and while the area changes, the Link screen shows only the
  game's logo, dimmed, and FF.

**Playing**
- **One screen (LAYOUT: SINGLE SCREEN):** the game fills the screen, and the Link slides in over it when you tap the arrow at
  the right edge or press L1. The game keeps running, and your buttons still play it.

  ![The Link screen slides in over the game with a tap on the arrow, and away again](gifs/12-two-screens-or-one.gif)

- **Save states (SAVE STATES):** four slots, each with a picture and the date, in the pause menu, the launcher and the Link
  screen. There's a quick save too, and CONTINUE goes back to where you left off.

  ![A new save fills the empty slot, and a second tap on LOAD brings back yesterday's](gifs/13-save-states-with-pictures.gif)

- **Rewind (REWIND):** hold L3 and X to go back in time. The game's own save is never undone.
- **Fast forward:** R1, or FF on the Link screen: three times the speed, no sound.
- **No slowdown (NO SLOWDOWN):** the emulated Game Boy gets extra speed, so the game doesn't slow down when the screen gets
  busy. On at first.
- **GBA mode (GBA MODE):** the game thinks it's on a Game Boy Advance, which gives you its brighter colours and the Tinkerbat
  dance. On at first.
- **Your buttons (CONTROLLER BUTTONS):** every button can be changed, with combos on L3. A touch pad shows when no
  controller is connected.
- **Saves in and out (IMPORT SAVE, EXPORT SAVE):** bring your save over from RetroArch or another emulator, and take it back
  again.

**Anywhere**
- **RetroAchievements (softcore):** unlocks show as cards over the game, and ACHIEVEMENTS lists the whole set. Off until you
  turn it on.

  ![An achievement's card comes up over the game, then the list of the whole set](gifs/14-retroachievements-built-in.gif)

- **Sign your ending:** while the credits roll, a card shows your play time, how much you completed, what you found and the
  date. TAP TO SIGN opens a field that fills the screen, and SIGNED CARDS keeps the cards you've signed.

  ![A tap opens the signing field, and the ending card comes back signed](gifs/15-sign-your-ending.gif)

- **Made from your ROM:** the letters, frames, icons, enemies and Shantae herself are read from your own ROM, and the launcher
  plays the title theme recorded from it.
- **App tours:** a few cards show you round the launcher and the Link screen the first time. APP TOUR shows them again.

## What you need
- **Android 6.0 or newer**, 64-bit (arm64-v8a).
- **Two screens** for the full layout. Played on the Retroid Pocket Duo and tested on the AYANEO Pocket S (one screen), and
  made for the Microsoft Surface Duo (spanned) or a second display too. On one screen the Link slides in from the right (see
  Screens).
- **Your own *Shantae* (USA) ROM:** a `.gbc` file, 4,194,304 bytes, CRC32 `E994B59B`. Another game is refused, and the ROM you
  had stays. Another version of *Shantae* is taken, but the launcher says UNKNOWN ROM, and the game or the Link screen may not
  work right with it.
- **Nothing else:** no BIOS is needed.

## Install
1. Download `Shantae.Dual.0.71.apk` from the Assets of the latest release:
   <https://github.com/Nihilspire/Shantae-Dual/releases/latest>
2. Open it on the device. The first time, Android asks you to allow installs from the app you opened it with (your
   browser or file manager).
3. Start **Shantae Dual**. A short tour comes up first: go through it, or choose **SKIP**.
4. Choose **PICK ROM** and pick your *Shantae* (USA) file. The app keeps its own copy, then records the title music from it,
   which takes a moment.
5. With only one screen, set SETTINGS > SCREENS > LAYOUT to **SINGLE SCREEN**.
6. Choose **START GAME**.

**Updating:** install the new APK over the old one. Your saves and settings stay.

**Uninstalling deletes** the game's save, your save states, signed cards, settings and the app's copy of your ROM. Use
SETTINGS > SYSTEM > EXPORT SAVE first to keep the game's save.

## Screens
SETTINGS > SCREENS > LAYOUT:

| LAYOUT | Main screen | Second screen |
|---|---|---|
| **SECOND SCREEN** (default) | The game | The Link screen. With no second screen, LINK SCREEN in the pause menu puts it over the game |
| **SINGLE SCREEN** | The game, with the Link sliding in from the right over it: tap the arrow at the edge, press L1, or choose LINK PANEL in the pause menu | Not used |

The other rows on that page:
- **LINK BUTTONS** makes the Link screen's tabs and its dance list easier to hit: NORMAL, LARGE or LARGER.
- **SPLIT** shares one screen between the game and the Link. AUTO does it at the hinge of a Surface Duo; SIDE BY SIDE and TOP +
  BOTTOM always do, with a HINGE GAP if you want one. **SWAP SCREENS** trades the two halves.
- **LINK SIDE PANEL** puts the Link beside the game on a wide screen.
- **SECOND DISPLAY** (on) sends the Link to a second screen or TV.

With SINGLE SCREEN, only LAYOUT and LINK BUTTONS are there.

## Controls
Named as on a Nintendo-style pad: B is the bottom face button, A the right one, Y the left and X the top.

| Button | Does |
|---|---|
| D-pad or left stick | D-pad |
| B, A | B, A |
| Y, X | Turbo B, turbo A |
| Select, Start | Select, Start |
| Back, Select + Start, or the pad's home button | Pause menu. If the Link is over the game, the first press closes that |
| L1 | Slides the Link in and out (SINGLE SCREEN) |
| R1 | Fast forward on and off |
| L2, R2 | Quick save, quick load |
| L3 held, with L1 / L2 / X / R1 | Save slot 1 / load slot 1 / rewind (held) / fast forward |

**Keyboard:** the arrow keys, Z and X for B and A, Right Shift for Select, Enter for Start, Esc for the pause menu, Tab for
fast forward, F5 and F7 for quick save and load.

Every button and combo can be changed in SETTINGS > CONTROLS > CONTROLLER BUTTONS: pick one, then press its new button. RESET
TO DEFAULT puts everything back. The touch pad (TOUCH PAD: AUTO, ON or OFF, and PAD OPACITY) hides while a controller is
connected. The Link screen is used by touch.

## The Link screen
Tap a tab at the bottom to switch: **SHANTAE**, **MAP** and **PROGRESS** (HERO, MAP and PROG where there's little room). On a
wide Link screen, SHANTAE stays on the left beside the other two. The music note opens the dances, the gear opens OPTIONS, and
**FF** turns fast forward on and off.

**MAP** has a column of buttons at its left. Each opens a card, and a tap on the card closes it. Only the signpost opens a list
of its own, and MAP goes back from there:

| Button | Opens |
|---|---|
| Arrow | THIS PLACE LEADS TO: where each way out goes |
| Door (in towns) | The town's doors and what's behind each. The way out is teal |
| Heart | TO COLLECT HERE: what there is to find, and how many are left |
| Rooms (in caves and other places made of several rooms) | ALL ROOMS HERE: every room in one picture |
| Signpost | SEQUIN LAND SIGNPOSTS: what's west and east of each one |

**PROGRESS** has four lists: ITEMS (tap a row for hints), MONSTERS (MOBS where there's little room), STORY and STATS.

**OPTIONS** has the four save states, PAUSE GAME, APP TOUR, and BACK TO GAME when the Link covers the game.

While the pause menu is open, the Link screen keeps its last view, dimmed.

## Settings
**Launcher:** CONTINUE (once there's a place to go back to), START GAME, SAVE STATES, ACHIEVEMENTS (once the set has loaded),
PICK ROM or CHANGE ROM, SETTINGS, EXIT. **Pause menu:** RESUME, LINK SCREEN or LINK PANEL (when the Link isn't showing), SAVE
STATES, ACHIEVEMENTS (once the set has loaded), SIGNED CARDS (once you've signed one), SETTINGS, RESET, QUIT TO TITLE. RESET
asks first, and so does START GAME if it would take CONTINUE's place.

SETTINGS has a page for each of these:
- **DISPLAY:** SHAPE (10:9), INTEGER SCALE (OFF), COLORS (GBC LCD), ALL SPRITES (ON), SCREEN LOOK (OFF), WIDE VIEW (ON), 16:9
  BORDERS (ON), SHOW FPS (OFF).
- **SCREENS:** LAYOUT (SECOND SCREEN), LINK BUTTONS (NORMAL), SPLIT (AUTO), SWAP SCREENS (OFF), LINK SIDE PANEL (OFF), SECOND
  DISPLAY (ON). See Screens.
- **CONTROLS:** TOUCH PAD (AUTO), PAD OPACITY (70%), CONTROLLER BUTTONS.
- **SOUND:** GAME SOUND (ON), MENU MUSIC (TITLE THEME; SEQUIN NIGHTS is the app's own tune).
- **GAMEPLAY:** NO SLOWDOWN (ON), GBA MODE (ON; a change takes effect after RESET), REWIND (ON).
- **RETROACHIEVEMENTS:** ON or OFF (OFF at first), LOG IN or LOG OUT, and ACHIEVEMENTS once the set has loaded.
- **SIGNED CARDS** (on the launcher, once you've signed one): your signed ending cards, newest first.
- **SYSTEM:** CHANGE ROM, SKIP LAUNCHER (OFF), RECORD TITLE MUSIC, IMPORT SAVE, EXPORT SAVE, and APP TOUR on the launcher.

**PLAYTEST CODES:** enter the Konami code on the launcher, and GAMEPLAY gets a page of cheats, with ROOM WARP to 65 places and
an experimental 3D VIEW of the levels.

## Saves
- **The game's own save** works as on the cartridge.
- **CONTINUE** starts where you left off: the app saves your place when you leave the game.
- **SAVE STATES:** the same four slots are in the pause menu, the launcher (to load) and the Link screen. SAVE on an empty slot
  saves at once. SAVE on a used one, and LOAD, ask SURE? and take a second tap.
- **Quick save and load** (L2 and R2) use a save of their own, not one of the four slots. L3 and L1 save to slot 1
  without asking, and L3 and L2 load it.
- **IMPORT SAVE** (SETTINGS > SYSTEM, on the launcher) takes RetroArch's `.srm` or another emulator's save file, as long as
  there's a game in it that *Shantae* itself would load. It replaces the game's save and your save states, and asks first. If it
  says TURN OFF SAVE COMPRESSION, do that in RetroArch and save again there.
- **EXPORT SAVE** (the same page, in the pause menu too) writes the game's save to a `.srm` file wherever you choose.
- Save states are kept in `Android/data/com.jack.shantaedual/files/states`.

## RetroAchievements
SETTINGS > RETROACHIEVEMENTS: turn it ON, then LOG IN with your RetroAchievements.org name and password.
- **Softcore only.** Save states, rewind and fast forward all stay usable; hardcore isn't offered.
- **Your password** is typed into the app's own box and sent once to retroachievements.org. The app keeps only the login
  token it gets back. LOG OUT forgets it.
- **ACHIEVEMENTS** (launcher, pause menu and the RETROACHIEVEMENTS page): the whole set with badges, what you have, and how far
  along the counted ones are. Progress is saved with each save state.

## What the app touches
- **Your game:** the Link screen reads the running game's memory. It changes one thing there, the equipped item, when you tap
  one, and a tapped dance presses the buttons for you. WIDE VIEW makes the game wake its enemies a little further out. Your ROM
  is copied into the app when you pick it, and only read.
- **Your storage:** save states and crash reports in the app's own folder, `Android/data/com.jack.shantaedual/files`. A
  crash report goes next to your ROM too, if you choose that (see below).
- **Internet:** only for RetroAchievements, and nothing is sent while it's OFF. With it on, retroachievements.org gets your
  user name, the game you play (found by the ROM's fingerprint, not the ROM), each achievement you unlock and, every couple of
  minutes while you play, what you're doing in the game (rich presence). The badges are downloaded from it once and kept.

## Shantae Link (with RetroArch)
The Link screen on its own, for *Shantae* running in RetroArch on the same device. Download `Shantae.Link.0.21.apk` from
[release v0.66](https://github.com/Nihilspire/Shantae-Dual/releases/tag/v0.66). Leave the Shantae Dual on that page alone: it
refuses every ROM, and the latest release fixes that.

It needs Android 6.0 or newer and RetroArch, best a nightly build, with the Gambatte or mGBA core and Settings > Network >
Network Commands on (port 55355). Start the game in RetroArch, start Shantae Link on the second screen, and pick the same ROM.
The details: [linkapp/README.md](linkapp/README.md).

- **It has** the map and its cards, the items to equip, the list of dances, the enemies, the hints, boss health and the shop
  helper, with buttons for RetroArch's menu, fast forward and save states.
- **It doesn't have** WIDE VIEW, dances at a tap or anything else that's the emulator's work here.
- **RetroAchievements' hardcore mode** works with it, as the Link only reads the game. Two things to know: equipping an item
  from the Link screen changes the game's memory, so RetroArch turns hardcore off, and in hardcore RetroArch refuses the save
  state buttons.

## Shantae Dual 3DS (alpha)
The same game core and Link screen on a New 3DS or New 2DS: the game in WIDE VIEW across the top screen, the Link on the touch
screen. Download `Shantae.Dual.3DS.0.28-alpha.cia` from
[release v0.66](https://github.com/Nihilspire/Shantae-Dual/releases/tag/v0.66), install it with FBI, and put your *Shantae*
(USA) ROM in the SD card's `3ds` folder. Sound needs the DSP firmware dump, `3ds/dspfirm.cdc`.

It doesn't have SCREEN LOOK, REWIND, RetroAchievements, the L3 combos, IMPORT SAVE, EXPORT SAVE, crash reports or the 3D view.
On an old 3DS, WIDE VIEW stays off and the game runs below full speed; nobody has tried it on a real one. The details:
[native/ctr/README.md](native/ctr/README.md).

## Not tested
- **Rewind, the L3 combos, IMPORT SAVE, EXPORT SAVE and crash reports** were tested on a PC, not one by one on a handheld.
  REWIND keeps a state of every frame, so if the game runs slow on your device, turn it off first.
- **RetroAchievements** was tested against a stand-in server. With a real account, the set loads on the Retroid Pocket Duo,
  but the unlocks weren't gone through there.
- **The Surface Duo** hasn't run it.
- **Shantae Link 0.21 and Shantae Dual 3DS 0.28-alpha** were tested on a PC. Older versions of both have run on real devices.

## Known issues
- **WIDE VIEW:** an enemy can appear just inside the edge of the picture instead of beyond it. And the game has room for 32
  objects at a time, while more of the level is awake than on a Game Boy: in a very crowded room something can be missing.
- **The logo at odd moments:** a transformation counts as a scene for about a second. Talk on a town's street doesn't count, so
  the map stays up.
- **STATS** counts a dance twice if you press Select first and then tap the dance.
- **RetroAchievements offline:** an unlock earned offline is sent when the connection comes back. If the app is closed
  first, it's lost.

Found a problem? Message me on [Discord](https://discord.com/users/195702334087626752) or put a note on the github, with your
device, its Android version and what you were doing.

**If the app closes by itself:** the next start writes down what went wrong and shows a box, "Shantae Dual closed
unexpectedly". **Save next to ROM** asks for your ROM's folder and puts the report there. The newest ten are also in
`Android/data/com.jack.shantaedual/files/reports`. Send that file. It holds the app's last steps, the device and its screens,
the app's settings and the error, and never your RetroAchievements login.

## Source and licence
Shantae Dual is free software under the GNU General Public License, version 2 or later, except for WIDE VIEW's drawing: that
part is under the PolyForm Noncommercial License 1.0.0 (see Credits), so Shantae Dual stays noncommercial. It comes without any
warranty. This repository is its source, and the licence texts are in `app/assets/licenses` and in the APK. If you do use
parts of it in your project, please credit me as a "playtester".

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Source layout
| Path | |
|---|---|
| `app/` | The Android app (Java, no AndroidX). `assets/menu` is the launcher and pause menu, `assets/link` the Link screen (HTML and JS), `assets/view3d` the 3D view |
| `native/` | The gambatte frontend (`gbcore.c`), WIDE VIEW (`wide.c`), rewind, crash reports, the JNI layer, the title music's recording (`extract.c`), a desktop test driver (`drive.c`), RetroAchievements (`ra.c`, `rcheevos/`) and `gambatte-dual.patch`. `ctr/` is the New 3DS port (C, libctru) |
| `linkapp/` | Shantae Link for Android (a WebView and RetroArch's network commands) |
| `tools/` | Build scripts, toolchain setup, JNI and log headers, reverse-engineering scripts (`tools/re`) |
| `tests/` | Driver, page, menu, WIDE VIEW, 3D view, dance and RetroArch tests (they need your own ROM and dumps made from it) |
| `docs/` | Porting notes, older screenshots |
| `out/` | `android/libshantaedual.so`, prebuilt, so the APK builds without rebuilding the core, and `libcxx/`, its config headers |

**Building** for Android (no NDK needed):
```
bash tools/setup_toolchain.sh      # bionic headers, stub libs, compiler-rt, libc++ 18.1.8 headers, gambatte @ 77f2567 + patch
bash tools/build_apk.sh            # -> out/Shantae Dual <ver>.apk
bash tools/build_link_apk.sh       # -> out/Shantae Link <ver>.apk (no native code)
```
Needs clang, lld, llvm, git, python3, aapt, zipalign, apksigner, dalvik-exchange, openjdk-17 and android.jar (API 33, from
github.com/Sable/android-platforms) at `~/src/platforms/android-33/android.jar` or in `ANDROID_JAR`. The signing keys aren't in
the repository: without them the build makes new ones, with the password in a `.pass` file beside each, and an APK signed with
a new key can't update an installed copy.

**Building** for the New 3DS (devkitPro's 3ds-dev, so devkitARM and libctru, and ImageMagick):
```
export DEVKITPRO=/opt/devkitpro DEVKITARM=/opt/devkitpro/devkitARM
make -C native/ctr GAMBATTE=$HOME/src/gambatte        # -> out/ctr/Shantae Dual 3DS.3dsx
bash native/ctr/cia/build_cia.sh                      # -> out/ctr/Shantae Dual 3DS.cia
```
`GAMBATTE` is the patched gambatte that `setup_toolchain.sh` checks out. The `.cia` also needs makerom
(3DSGuy/Project_CTR) and bannertool (carstene1ns/3ds-bannertool).

## Credits
- **Emulation:** libretro-gambatte (GPL-2.0, <https://github.com/libretro/gambatte-libretro>), commit `77f2567`, with
  `native/gambatte-dual.patch`: the NO SLOWDOWN overclock, ALL SPRITES, memory reads without side effects, access to the Game
  Boy Color's palettes, the hook WIDE VIEW reads the game's sprite list through, a faster sound resampler, and a write tracer
  for desktop builds.
- **WIDE VIEW's drawing** (`native/wide.c`): adapted from the Shantae recomp's expanded view
  (<https://github.com/vibecodekun/shantaerecomp>), PolyForm Noncommercial License 1.0.0.
- **RetroAchievements:** rcheevos 12.3.0 (MIT, <https://github.com/RetroAchievements/rcheevos>), unmodified, in
  `native/rcheevos`. The code around it (`native/ra.c`, `ra.h`, `rajni.c`) is this project's own. This app isn't affiliated with
  RetroAchievements.org.
- **Libraries:** compiler-rt's builtins and libc++ 18.1.8's headers (Apache-2.0 with the LLVM exception,
  <https://github.com/llvm/llvm-project>), unmodified. On the 3DS, libctru (zlib, <https://github.com/devkitPro/libctru>) and
  newlib (BSD-style licences), as devkitARM builds it.
- **RAM map:** worked out for this app by tracing the running game in the desktop driver (`native/drive.c`). The first boss
  health addresses came from TASVideos.

*Shantae* is a trademark of WayForward Technologies; *Shantae* (GBC) © Matt Bozon. This project isn't affiliated with or
endorsed by WayForward or Capcom.

## RAM / ROM used (Shantae USA)
`C39D` game state (2 playing, 5 dialogue, 0 title and menus), `CBFD` map, `C3E9` time of day (+4 a frame, night from
`8000`), `CB43` / `CB45` Shantae X / Y, `C9FB` / `C9FD` camera, `CA70` 12 item counts, `CA7D` gems, `CA7F` lives,
`CA80` / `CA82` hearts / heart containers (4 units each), `CA84` equipped item, `CA8A` / `CA8B` squids / fireflies,
`CB38` / `CB39` stones / talismans, `CB3A-3B` dances, object nodes in WRAM bank 3 at `D000 + n * 7E` (`+2` script,
`+34` X, `+37` Y), a boss's health in its own node (`+64` in the Tinker ship's and the Golem's).
ROM (file offsets and bank:address): font `0x3964A3` (LZSS), the level data through the room's screen table
(`C9F9` / `C9FA`), object types `0A:4000`, signpost text `0xA5FE0`, the spawn window `01:506A` (widened by WIDE VIEW),
the sprite list `00:1DC6` and the scroll commit `00:0A57` (read by WIDE VIEW).
Everything the apps read, and how each address was found: [SHANTAE-RAM.md](SHANTAE-RAM.md).
