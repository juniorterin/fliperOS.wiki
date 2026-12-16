The emulators FliperOS ships or installs, the systems they run and the video mode each opens in. Every one opens from any frontend, from the desktop's **Games** menu, or from the console.

<img src="https://raw.githubusercontent.com/juniorterin/fliperOS/main/website/public/screenshots/anim/frontend-play.webp" width="480" alt="A game opened from the frontend">

| Page | What it covers |
| --- | --- |
| [KMS and X11](KMS-and-X11) | How each emulator reaches the tube, its video mode, running any program at 640x240, cards without low dotclocks |
| [GroovyMAME](GroovyMAME) | Arcade at native resolution: missing files, the package and building the newest |
| [RetroArch](RetroArch) | The cores, the light gun in every core, the D-pad, video, updating |
| [Flycast](Flycast) | Dreamcast, Naomi, Naomi 2 and Atomiswave |
| [Sega Model 2 and 3](Sega-Model-2-and-3) | Keisho, for both boards, with Vulkan or OpenGL |
| [PlayStation 2 and Namco 246/256](Namco-246-256) | PCSX2, and PCSX2x6 for Tekken 5, Soul Calibur II and the other Namco boards |
| [OpenBOR](OpenBOR) | Beat 'em up paks: information from the pak, each pak's own video mode, old paks |
| [Windows games](Windows-games) | Wine, Wine Staging, Steam and Heroic |
| [More emulators](More-emulators) | Dolphin, DuckStation, Hypseus Singe (laserdisc), KOF Final Attack, Odin (Sega Hikaru), xemu (Sega Chihiro), Neo Geo Launcher, CPS-2 Recomp, Copperline and Amiberry (Amiga), AmigaVision, PPSSPP (PSP) |
| [Fightcade 2](Fightcade-2) | Online matches |

## Every emulator

| Emulator | Systems | Comes | Video at 15 kHz |
| --- | --- | --- | --- |
| [GroovyMAME](GroovyMAME) | Arcade | In the image | Each game's own mode |
| [HBMAME](GroovyMAME#hbmame-hbgroovymame) | Arcade hacks and homebrews (`~/roms/hbmame`) | Downloads itself when you open its first game | Each game's own mode |
| [RetroArch](RetroArch) | Consoles and arcade, through its cores | In the image | Each game's own mode |
| [Flycast](Flycast) | Dreamcast, Naomi, Naomi 2, Atomiswave | In the image | 640x240 |
| [PCSX2](Namco-246-256#pcsx2-playstation-2) | PlayStation 2 | In the image | 640x240 |
| [PCSX2x6](Namco-246-256#pcsx2x6-namco-system-246-and-256) | Namco System 246, 256, Super 256 | In the image | 640x240 |
| [Dolphin](More-emulators#dolphin-gamecube-wii-triforce) | GameCube, Wii, Triforce | In the image | 640x240 |
| [Keisho](Sega-Model-2-and-3) | Sega Model 2 and Model 3 | In the image | 640x240 at 57.524 Hz |
| [OpenBOR](OpenBOR) | Beat 'em ups | Downloaded (the AnyBOR core, when the first pak opens) | The mode of RetroArch's CRT engine |
| [Hypseus Singe](More-emulators#hypseus-singe-laserdisc) | Laserdisc | In the image | 640x240 |
| [DuckStation](More-emulators#duckstation-playstation) | PlayStation | Downloaded | 640x240 |
| [Fightcade 2](Fightcade-2) | Online arcade matches | Downloaded | Each game's own mode |
| [Odin](More-emulators#odin-sega-hikaru-and-gaelco-3d) | Sega Hikaru and Gaelco 3D arcades (`~/roms/odin`) | Downloads itself when you open its first game | 640x480 (interlaced at 15 kHz) |
| [xemu](More-emulators#xemu-sega-chihiro) | Sega Chihiro arcades (`~/roms/chihiro`) | Downloads itself when you open its first game | 640x480 (interlaced at 15 kHz) |
| [Neo Geo Launcher](More-emulators#neo-geo-launcher-neo-geo-and-neo-geo-cd) | Neo Geo and Neo Geo CD, recompiled to native code (`~/roms/neogeolauncher`) | Downloads itself when you open its first game; updates itself | 320x224 |
| [CPS-2 Recomp](More-emulators#cps-2-recomp-capcom-cps-2-and-cps-1) | Capcom CPS-2 and CPS-1, recompiled to native code (`~/roms/cps2recomp`) | Downloads itself when you open its first game; updates itself | 384x224 |
| [Copperline](More-emulators#copperline-commodore-amiga) | Commodore Amiga, CD32 and CDTV (`~/roms/copperline`) | Downloads itself when you open its first game; updates itself | 640x288 at 49.92 Hz |
| [Amiberry](More-emulators#amiberry-commodore-amiga) | Commodore Amiga, CD32 and CDTV (`~/roms/amiberry`) | Downloads itself when you open its first game; updates itself | 640x288 at 49.92 Hz |
| [PPSSPP](More-emulators#ppsspp-playstation-portable) | Sony PlayStation Portable (`~/roms/psp`) | Downloads itself when you open its first game; updates itself | 640x240 |
| [KOF Final Attack](More-emulators#kof-final-attack-ikemen-go-43) | One game, Ikemen GO | Downloaded or from your copy | 320x240 |
| [Wine, Wine Staging](Windows-games) | Windows games | From the Extras | The game's video mode |
| [Steam, Heroic](Windows-games#steam-and-gog) | PC games | From the Extras | Inside the desktop |

"640x240" is the default for games taller than 240 lines; **Setup > Video Setup > Interlaced hacks** can make each program interlaced instead ([Interlaced, colour and scanlines](Picture-filters)). On 25/31 kHz monitors and LCDs they run at 640x480.

## Installing and updating

**Setup > Games > Emulators & Games** lists them all, installed or not, with the version you have and the one the latest update brings. One that is missing installs from there, or by itself the first time one of its games opens. The packaged ones can also **Build the newest**. See [Games Setup](Setup-Games#emulators--games).

## In every emulator

Every emulator opens through FliperOS's wrappers, so every game gets the same things:

- your panel's buttons, from **Setup > Joysticks > Button mapping** ([Controls](Controls));
- **coin + Start** to quit and **coin + button 1** for the emulator's menu ([Frontend controls](Frontend-controls#game-shortcuts));
- **Start + Down** for the FliperOS [on-screen menu](On-screen-menu): geometry, colour, the interlaced filter, quitting;
- [RetroAchievements](RetroAchievements) in RetroArch, DuckStation, PCSX2, Dolphin and Flycast;
- the marquee on a [Pixelcade or ZeDMD](LED-displays), and the [cloud backup](Cloud-backup) of saves and high scores;
- a log in `/opt/fliperos/logs/<program>.log`, also in the web panel's **System > Processes and logs**.

## Where sections moved

<a id="running-a-program-at-640x240"></a><a id="interlaced-hacks-640x240-filter-or-pure-interlaced"></a><a id="emulators--games"></a><a id="retroachievements"></a><a id="laserdisc-hypseus-singe"></a><a id="openbor"></a><a id="model-2"></a><a id="steam-and-gog"></a><a id="wine-and-wine-staging"></a><a id="namco-system-246-and-256-pcsx2x6"></a><a id="kof-final-attack"></a>
This page used to hold every emulator. Running a program at 640x240 is now on [KMS and X11](KMS-and-X11#running-a-program-at-640x240), interlaced hacks on [Interlaced, colour and scanlines](Picture-filters), Emulators & Games on [Games Setup](Setup-Games#emulators--games), RetroAchievements on [its page](RetroAchievements), and each emulator on the pages above.

See also: [Adding an emulator](Adding-an-emulator), [ROMs, BIOS and artwork](ROMs).
