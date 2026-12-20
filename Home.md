**FliperOS** is Ubuntu 24.04 (amd64) for arcade cabinets with a CRT monitor, in the style of GroovyArcade: a **15 kHz kernel** (kernel.org 6.18 LTS with the D0023R patches, the same as GroovyArcade's `linux-15khz`), Switchres, emulators and frontends ready to play, the **GunCon 2 light gun** working out of the box, and menus made for the tube's screen.

<img src="https://raw.githubusercontent.com/juniorterin/fliperOS/main/website/public/art/og-room.png" width="640" alt="A room of arcade cabinets running FliperOS">

The media is **installation-only** and follows the GroovyArcade flow: a boot menu with the frequency range, a spoken test of the video outputs, *Testing Results*, the **FliperOS Setup** and the installation to the HD/SSD. On the installed system the same Setup opens when the frontend closes.

The Setup is **`fliperos-setup`**, written in Bash: a graphical carousel on the cabinet, and a text menu made with [Gum](https://github.com/charmbracelet/gum) over SSH, both in the **Dracula** theme and drawn for the tube.

> In development: 0.36 is tested in a VM (QEMU) and on a cabinet with a 15 kHz CRT, and updates keep coming between versions.

[![Telegram group](https://img.shields.io/badge/Telegram-join%20the%20group-26A5E4?logo=telegram&logoColor=white)](https://t.me/fliperos15khz) [![Discord server](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/cTmuAKZnht) Questions, photos of your cabinet and help from other users (on Discord, messages are translated between Portuguese, English, Spanish and Italian). Each release is posted in both, with pictures and how the new features work.

## Start here

<img src="https://raw.githubusercontent.com/juniorterin/fliperOS/main/website/public/screenshots/anim/install.webp" width="480" alt="Installing FliperOS">

| Page | What it covers |
| --- | --- |
| [Video cards](Video-cards) | Which cards work, native resolution or super resolution, changing the card |
| [AMD cards](Video-cards-AMD) | The Radeons, the drivers and Vulkan, GCN 2 and 3 with DVI-I, APUs, the cards GroovyArcade reports |
| [NVIDIA cards](Video-cards-NVIDIA) | nouveau and the low resolution test, NVIDIA's own driver |
| [Intel graphics](Video-cards-Intel) | Super resolution, the 240p mode, the limits of the Intel HD |
| [Converters](Converters) | DisplayPort or HDMI to VGA: which ones, what to expect |
| [ATOM-15](ATOM-15) | 15 kHz from power on, in the card's BIOS, at your own risk |
| [Monitors](Monitors) | Which preset for your tube, centring the picture, what goes between the card and the monitor |
| [Install](Install) | Writing the media, the boot menu, the video output test, installing to the HD/SSD, Recovery Mode |
| [Black screen](Black-screen) | What to try when the tube shows nothing or some games go black, getting in without a picture |

## The installed system

<img src="https://raw.githubusercontent.com/juniorterin/fliperOS/main/website/public/screenshots/anim/setup-carousel.webp" width="480" alt="The graphical FliperOS Setup">

| Page | What it covers |
| --- | --- |
| [Installed system](Installed-system) | The boot, the first boot, the FliperOS menu, the map of the Setup, graphical and text menus |
| [Video Setup](Setup-Video) | Monitor type, orientation, resolution, geometry, extra monitors, the video driver, card firmware |
| [Audio and Network Setup](Setup-Audio-and-Network) | Sound card, volume, MAME audio latency, menu sounds, Wi-Fi, the internet check |
| [Games Setup](Setup-Games) | Installing and updating emulators, the boot frontend, a game at boot, the Extras |
| [System Setup](Setup-System) | Services, password, cabinet name, debug mode, the cartridge reader's firmware, the boot splash |
| [On-screen menu](On-screen-menu) | Start and Down over a game: profiles, geometry, colour, scanlines, the emulator menu, Quit |
| [Interlaced, colour and scanlines](Picture-filters) | 640x240 or interlaced per program, the flicker filter, colour calibration, scanlines for 31 kHz |
| [Updates and versions](Updates-and-versions) | Updates without a new ISO, installing at power off, going back to an earlier update, What's new |
| [RetroAchievements](RetroAchievements) | Signing in, hardcore mode, the bar over the game, the trophy badge in the game list |
| [Cloud backup](Cloud-backup) | High scores, saves and settings in Google Drive, Dropbox, WebDAV, SFTP or MEGA |
| [Power and volume buttons](Power-and-volume-buttons) | What the power button does on each screen, the volume keys, shutting down |
| [Desktop and theme](Desktop) | LXDE, the programs in the menu, disks, the controller as a mouse, the Dracula theme |
| [Remote access](Remote-access) | SSH and SFTP, the network share, AI assistants, lab mode |
| [Usage report](Usage-report) | The anonymous daily report for the FliperOS statistics: what goes, how to turn it off |

## Frontends

| Page | What it covers |
| --- | --- |
| [Frontends](Frontends) | Which frontend, choosing the one that opens at boot, where FliperOS keeps your lists and favourites |
| [FliperOS frontend](FliperOS-frontend) | The default game list: the system strip, three views, clones, RECENT and FAVOURITES, switch animations, the game menu, filters, the Tab menu, attract and commercial modes, the vertical monitor |
| [Themes](Themes) | The frontend drawn by an HTML theme (beta): installing a `.fliperos-theme.zip`, the Esqueleto theme, making your own, the SDK |
| [Theme tutorial](Theme-tutorial) | Making a theme step by step: a handheld-style home of systems with a settings gear, the games in a row, the Tab menu, coming back from a game, FliperOS's screens |
| [Frontend controls](Frontend-controls) | The buttons, the controls guide, coin + Start to quit, coin + button 1 for the emulator menu, changing them, joypad guides |
| [Physical media](Physical-media) | CDs, DVDs and cartridges (OSCR) in the frontend: play, rip to the folder, boot from media, the reader's firmware |
| [Attract-Mode Plus](Attract-Mode-Plus) | The Arcadeflow theme, real game names, the romlists and their cleanup, the art lines, an emulator by hand |
| [ES-DE and Pegasus](ES-DE-and-Pegasus) | Built on the cabinet, the 240p themes, the systems file, a system by hand |

## Games

| Page | What it covers |
| --- | --- |
| [ROMs, BIOS and artwork](ROMs) | The folders in `~` (`roms`, `bios`, `media`, `nvram`, `save`, `cheats`, `config`), unlocked arcade memory, custom folders on another disk |
| [External storage](External-storage) | Folder shortcuts, a second disk with the FliperOS folders, a Batocera filesystem with a core for each console, formatting a disk, a network folder (NAS, RetroNAS, PC) |
| [Downloader](Downloader) | MAME ROM and CHD sets by torrent, only the games your filter picks, and the free homebrew games |
| [BIOS](BIOS) | Download BIOS: what it looks for, RetroBIOS and the reference pack, the check at each menu opening |
| [Cheats](Cheats) | `~/cheats`: one folder per emulator and RetroArch core, each one reads its own cheats when the game starts |
| [ROM Cleaner](ROM-Cleaner) | The MAME ROM Cleaner (every parameter and preset) and the CHD Cleaner |
| [Scraper](Scraper) | Covers, screenshots, logos, videos and descriptions of the games, for every frontend |
| [Adding games](Adding-games) | Step by step: copy the games, make the frontend see them, real names, artwork, play; KMS or X11 command lines |
| [Game packages](Game-packages) | The three kinds of package (ROMs, PC games, themes), the format of the ROM packages, installing by command, writing a download program |
| [Custom games](Custom-games) | PC games (Windows and Linux) and programs that are not a ROM: packages (`.fliperos-customgame.zip`), adding your game from the cabinet, PortProton, the controller as a keyboard, squashfs, the command for other frontends |
| [Adding an emulator](Adding-an-emulator) | An emulator FliperOS doesn't ship, opened from every frontend in four steps |

## Emulators

| Page | What it covers |
| --- | --- |
| [Emulators](Emulators) | Every emulator, what it runs, how it comes and its video mode; what every game gets |
| [KMS and X11](KMS-and-X11) | How each emulator reaches the tube, running any program at 640x240, cards without low dotclocks |
| [GroovyMAME](GroovyMAME) | Arcade at native resolution, missing files, the package, GroovyMAME in X |
| [RetroArch](RetroArch) | The cores, the light gun in every core, the D-pad, video, updating |
| [Flycast](Flycast) | Dreamcast, Naomi, Naomi 2 and Atomiswave: folders, BIOS, picture, updating |
| [Sega Model 2 and 3](Sega-Model-2-and-3) | Keisho for both boards: Vulkan or OpenGL, outputs, speed, coming from Supermodel |
| [PlayStation 2 and Namco 246/256](Namco-246-256) | PCSX2, and PCSX2x6 for the Namco boards: the files of a game, packed games, what was tested |
| [OpenBOR](OpenBOR) | Paks in the frontends, information from the pak, each pak's video mode, old paks |
| [Windows games](Windows-games) | Wine, Wine Staging, Steam and Heroic |
| [More emulators](More-emulators) | Dolphin, DuckStation, Hypseus Singe (laserdisc), KOF Final Attack |
| [Fightcade 2](Fightcade-2) | Online matches: download through the Setup, ROMs, the lobby, matches in each game's native resolution, keys |

## Controls

| Page | What it covers |
| --- | --- |
| [Controls](Controls) | Setup > Joysticks item by item, the shortcuts in games, where each control is set |
| [Button mapping](Button-mapping) | Each controller's player and buttons, arcade panel or joypad, keyboard encoder, Buttons layout |
| [Bluetooth](Bluetooth) | Pairing wireless controllers, players, forgetting |
| [Controller light](Controller-light) | DualSense, DualShock 4 and 8BitDo lights, the Ultimate 2 roulette |
| [Haptic events](Haptic-events) | Controller vibration in the menu, the frontends and when a game opens or closes: about 40 presets per event |
| [Light guns](Light-guns) | The GunCon 2: calibration, several guns, the screen flash, the gun in each emulator and RetroArch core |
| [Wheels, LPT and quirks](Wheels-and-quirks) | Wheel and pedal calibration, parallel port joysticks, USB quirks, controllers in SDL |

## Cabinet hardware

| Page | What it covers |
| --- | --- |
| [LED displays](LED-displays) | The marquee that follows the frontend and the game: what it shows, art for the display, the menu animations |
| [Pixelcade](Pixelcade) | The Pixelcade LED or LCD marquee: installing it, the paid art pack, each frontend, DOFLinx effects |
| [ZeDMD](ZeDMD) | The open-source LED display: installing it, the startup animation, the firmware version and how to update it |
| [ArcadeDMD](ArcadeDMD) | The live score, lives and credits of MAME and RetroArch games on the display, with a scene for each game; updated by itself |
| [Versus score](Versus-score) | The match score of fighting games on the display, in GroovyMAME, RetroArch with FBNeo and Model 2 |
| [Scoreboard games](Scoreboard-games) | The list of games with the versus score and the high scores, and which emulator has each |
| [Multiple monitors](Multiple-Monitors) | Two or three arcade monitors on one card: the Setup, the multi-screen games in GroovyMAME (Darius, Punch-Out!!) and Flycast (F355 Challenge), how it works |
| [Screen switch](Screen-switch) | A 15 kHz tube and a 31 kHz monitor (PC monitor, EDTV plasma) on one cable: FliperOS reads which one is there and uses its video without a restart; swapping with the cabinet on |
| [DIY hardware](DIY-hardware) | Open-source projects to build with an Arduino, a Raspberry Pi Pico or an ESP32: control panel encoders, spinner, light gun, LED display, button lights, the cartridge reader |
| [Latency](Latency) | The Standard and Low latency modes, what each tweak does, recommended hardware, how to measure |
| [CPU and speed](CPU-and-speed) | Why one fast core sets the speed, where a Model 3 frame goes, Turbo Boost in the BIOS and how to tell it is on, reading the CPU use of a game |

## Network

<img src="https://raw.githubusercontent.com/juniorterin/fliperOS/main/website/public/screenshots/anim/web-live.webp" width="480" alt="The web panel's live screen">

| Page | What it covers |
| --- | --- |
| [Web panel](Web-panel) | The cabinet from a phone or PC at http://fliperos.local: signing in, more than one cabinet, the four areas, the tasks drawer, the JSON API |
| [Web panel: Frontend](Web-panel-Frontend) | The cabinet drawing, now playing, the LED marquee preview, picking a game and playing it, the game sheet |
| [Web panel: Live](Web-panel-Live) | The screen live with sound, quality, and the OBS pages: live screen, marquee, controller, the delay for OBS |
| [Web panel: Library](Web-panel-Library) | Installing emulators, the Downloader and Download BIOS, the ROM filter, the art, files |
| [Web panel: System](Web-panel-System) | Status and logs, every Setup setting while you play, RetroAchievements, cloud backup, terminal, lab mode |
| [Controller on the stream](Controller-overlay) | Your stick and buttons lighting up on the live stream, as a page for OBS, restyled in the panel with a live CSS editor |
| [Linked cabinets](Linked-cabinets) | The games that link several machines (Daytona, the Tournament Battle, Scud Race and more): cabinets, players, screens, master and slave, each emulator |
| [Party and net play](Net-play) | More players than one cabinet's controls: RetroArch net play, Flycast GGPO, GroovyMAME lockstep, Dolphin |
| [Matchmaker](Matchmaker) | Online play: duel cards, open parties, GroovyMAME rollback, Flycast GGPO with Dreamcast, the game copied from the other cabinet, FairPlay |
| [Online connection](Online-connection) | A direct path more often: CGNAT, IPv6 on the router, UDP port 51888, cable |

## For developers

| Page | What it covers |
| --- | --- |
| [Development](Development) | Where to start: what to read to change something, build the ISO, package a program, publish an update or make a release |
| [Development environment](Development-environment) | What runs where on Windows, the rules that protect the build and Docker, working in a shared repository |
| [Making a change](Making-a-change) | Where the code lives, the tests, trying a change on a cabinet, the docs and the commit |
| [Packages](Packages) | The `.deb` recipes, building, versions and publishing them to GitHub |
| [Making a release](Making-a-release) | The whole release in order: packages, update, changelog, version, tag, build and posts |
| [Variables](Variables) | The build options, environment variables, recipe fields, secrets and state files |
| [15 kHz kernel](Kernel-15-kHz) | The kernel and the patches |
| [Build and tests](Build-and-tests) | Building the ISO in Docker, the build options, the ISO audit, publishing the release, the tests, updating a cabinet over the network |
| [Publishing updates](Publishing-updates) | Making and publishing a FliperOS update, and lining it up with a new ISO |
| [Commands](Commands) | The `fliperos-*` commands for a terminal: launching, updates, games, controls, cloud, logs |
| [Architecture](Architecture) | How `fliperos-setup` is organized, the other components (splash, network, diagnostics) and what each file in the repository is |
| [Sources](Sources) | Where each part came from: GroovyArcade, Switchres and the other projects consulted |
| [References](References) | A link to every program, library, driver, data source and font FliperOS uses, and what for |

The pages of this wiki are kept in the repository, in [`docs/wiki`](https://github.com/juniorterin/fliperOS/tree/main/docs/wiki), and published here by `tools/wiki-publish.sh`: to fix a page, change the file there.
