# Pocket Pop 64

**An ES-DE style front end for the SummerCart64, in the look of the Pocket Pop theme.**

![Pocket Pop 64 systems carousel](docs/screenshots/systems-carousel.png)

Pocket Pop 64 replaces the SummerCart64's file list with the screens of a modern game front end. It finds every
game on the SD card, sorts them by system and shows them with box art, screenshots, marquees and descriptions
scraped with ES-DE or Skraper, in twenty colour schemes. It is built on
[sc64-savestates](https://github.com/john-steinmeyer/sc64-savestates), so N64 games can also have save states,
suspend and resume, a virtual Controller Pak, slow motion, FreeCam and screenshots taken in the game.

All screenshots on this page were taken on a real N64 with a SummerCart64.

## Features

**Front end**
- Systems appear only when games for them are on the card: Nintendo 64, 64DD, NES, Super Nintendo, Game Boy,
  Game Boy Color, Master System, Game Gear, SG-1000, Channel F, MSX and ZX Spectrum, plus Favourites, Last Played
  and All Games.
- Two systems screens, a carousel and a hero grid.
- Six games screens: Details, Cover List, Screenshot & Marquee, Basic List, and 4x4 and 5x5 box art grids.
- Folders inside a system's folder (Widescreen, Translations, Homebrew...) show as folders, so different versions
  of a game stay apart.
- Twenty colour schemes from the Pocket Pop theme, and small, medium and large text.
- Artwork loads only once the cursor rests, so scrolling through hundreds of games stays quick.

**Artwork and game details from ES-DE**
- Uses ES-DE's own folders: covers, miximages, screenshots, titlescreens, marquees, 3dboxes and physicalmedia,
  in PNG or JPG, plus `gamelist.xml` for descriptions, year, genre, players, developer and rating.
- Pictures pair up with ROMs even when the names differ: tags in brackets, word order, "The", punctuation and,
  for N64 games, the title stored inside the ROM are all taken into account.
- A Python tool (`tools/pocketpop64_prep`) shrinks a whole ES-DE or Skraper media folder to the sizes the menu
  uses and puts it in the right place.

**Ready to Play and loading**
- A themed screen before each N64 game: a large picture you can flip through, the game's details, its save type,
  region and paks, and its save state, virtual pak, slow motion and screenshot settings.
- A themed loading screen with the game's marquee and progress bars.

**Save states and in-game features** (from sc64-savestates, with an Expansion Pak, switched on per game)
- Save states: L + R + Up to save, L + R + Down to load, R + Z + Start for a panel of slots with thumbnails.
- Suspend and resume, Exit to menu, slow motion and frame step, FreeCam, and a virtual Controller Pak on the SD
  card.
- Screenshots in a game with a button you choose, and in the menu with L. A screenshot browser shows both,
  game by game.

**User guide on the console**
- Start > User guide explains every button, where games and artwork go, scraping, emulators, save states,
  the in-game panel, the virtual pak, hotkeys, screenshots and troubleshooting, in 21 topics.

## Screenshots

| | |
|---|---|
| ![Systems hero grid](docs/screenshots/systems-hero-grid.png)<br>Systems: hero grid | ![Screenshot and marquee layout](docs/screenshots/games-screenshot-and-marquee.png)<br>Games: Screenshot & Marquee |
| ![Box art grid](docs/screenshots/games-box-art-grid.png)<br>Games: Box Art Grid 4x4 | ![Favourites in the Details layout](docs/screenshots/favourites-details.png)<br>Favourites: Details |
| ![Ready to Play](docs/screenshots/ready-to-play.png)<br>Ready to Play | ![Screenshot browser](docs/screenshots/screenshot-browser.png)<br>Screenshot browser |
| ![User guide](docs/screenshots/user-guide.png)<br>User guide | ![Systems carousel](docs/screenshots/systems-carousel.png)<br>Systems: carousel |

## What you need

- A SummerCart64 with up-to-date firmware (see the [SummerCart64 documentation](https://summercart64.dev)).
- An SD card with your games.
- For save states and the other in-game features: an Expansion Pak. Everything else works without one.
- For games of other systems: their emulators, which are not included (see below).

## Installing

1. Back up your SD card, and keep your current `sc64menu.n64` somewhere safe.
2. Download `PocketPop64-v1.0.0.zip` from the [Releases](../../releases) page.
3. Copy its contents to the top of the SD card. It replaces `sc64menu.n64` and adds a `menu` folder.
4. Put your games anywhere on the card, in any folders (not inside `menu`).
5. Switch the console on. Pocket Pop 64 looks through the card and opens on the systems screen.

To go back to the stock menu, put your old `sc64menu.n64` back.

## Adding artwork

Pocket Pop 64 reads ES-DE's layout, so scraped media can be copied straight across:

```
menu/pocketpop/media/<system>/<type>/<ROM name>.png
menu/pocketpop/gamelists/<system>/gamelist.xml
```

`<system>` is one of `n64`, `n64dd`, `nes`, `snes`, `gb`, `gbc`, `mastersystem`, `gamegear`, `sg-1000`,
`channelf`, `msx` or `zxspectrum`, and `<type>` one of `covers`, `miximages`, `screenshots`, `titlescreens`,
`marquees`, `3dboxes` or `physicalmedia`. Smaller pictures load faster: the prep tool shrinks them for you.

```
python3 tools/pocketpop64_prep/pocketpop64_prep.py --help
```

Then choose Start > Rescan SD card. The user guide's Artwork, Artwork names and Scraping pages have the details.

## Emulators

Games for systems other than the N64 run in emulators that run on the N64. They are not included. Copy them to
`menu/emulators/` on the SD card:

| System | File |
|---|---|
| NES | `neon64bu.rom` (Neon64) |
| Super Nintendo | `sodium64.z64` |
| Game Boy / Game Boy Color | `gb.v64` / `gbc.v64` (gb64) |
| Master System, Game Gear, SG-1000 | `smsPlus64.z64` |
| Channel F | `Press-F.z64` (Press-F-Ultra) |

## Controls

| Where | Button | What it does |
|---|---|---|
| Systems | D-pad, A | Choose and open a system |
| Games | Up / Down, C-Up / C-Down | Move, a page at a time |
| Games | Left / Right | Previous / next system (in the grids: move) |
| Games | A / B | Open a folder or choose a game / back |
| Games | Z | Favourite |
| Games | R | Change the layout |
| Ready to Play | A / B | Start the game / back |
| Ready to Play | Left / Right | Change the picture |
| Ready to Play | R | The game's options |
| Any menu screen | L | Screenshot of the menu |
| Any menu screen | Start | Pocket Pop 64 menu |
| In a game | L + R + Up / Down | Quick save / load (save states on) |
| In a game | R + Z + Start | Slot panel |

The in-game buttons can be changed per game or for every game. The full list is in the user guide.

## Save states

Save states come from sc64-savestates by John Steinmeyer. Switch them on for a game with R on the Ready to Play
screen, Save States, Enabled. They need an Expansion Pak and 8 MiB of SD card space per slot. The author reports
281 of the 299 games tested working; [docs/savestates.md](docs/savestates.md) has the full documentation,
the compatibility list and how it works.

## Building

Pocket Pop 64 builds like N64FlashcartMenu, with the libdragon version pinned in the `libdragon` submodule:

```
git clone --recursive <this repository>
cd PocketPop64
cd libdragon && make install tools-install && cd ..   # with N64_INST set and the MIPS toolchain installed
make all FLAGS=-DNDEBUG
```

`output/sc64menu.n64` is the file for the SD card. `PP_VERSION` sets the version shown in the user guide
(`make all PP_VERSION=1.0.1`). The Pocket Pop code is in `src/menu/views/pocketpop.c` and `src/menu/pocketpop/`;
the changes to the menu underneath are small and marked "Pocket Pop 64". See [CREDITS.md](CREDITS.md) for where
each part comes from.

## Credits

- **Pocket Pop theme and Pocket Pop 64:** Ben Dawson (Bentendo).
- **Save states, suspend and resume, virtual Controller Pak, slow motion, FreeCam and in-game screenshots:**
  [sc64-savestates](https://github.com/john-steinmeyer/sc64-savestates) by John Steinmeyer.
- **The menu underneath:** [N64FlashcartMenu](https://github.com/Polprzewodnikowy/N64FlashcartMenu) by
  Polprzewodnikowy, networkfusion and contributors.
- **[libdragon](https://github.com/DragonMinded/libdragon)**, and the libraries in `src/libs`.

Not affiliated with Nintendo, the SummerCart64 project or ES-DE. Game names, box art and screenshots belong to
their owners and are not part of this project.

## Licence

- The menu's **code** is licensed under the **GNU Affero General Public License v3.0**, as N64FlashcartMenu and
  sc64-savestates are: see [LICENSE.md](LICENSE.md).
- Pocket Pop's **pictures and sounds** (`assets/pocketpop/` and the navigation sounds) are licensed under
  **CC BY-NC-SA 4.0**, and its **pixel fonts** under **CC0 1.0**: see [ASSETS-LICENSE.md](ASSETS-LICENSE.md).
