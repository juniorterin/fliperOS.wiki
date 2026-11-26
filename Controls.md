Controllers on FliperOS: arcade panels, joypads, Bluetooth pads, light guns, wheels. Set them once in **Setup > Joysticks**, and every emulator, frontend and menu uses them.

<img src="https://raw.githubusercontent.com/juniorterin/fliperOS/main/website/public/screenshots/gui/joysticks.webp" width="480" alt="Setup > Joysticks">

| Page | What it covers |
| --- | --- |
| [Button mapping](Button-mapping) | Each controller's player and buttons, arcade panel or joypad, the keyboard encoder, Buttons layout for 1 to 5-button games |
| [Bluetooth](Bluetooth) | Pairing wireless controllers |
| [Controller light](Controller-light) | The colour of DualSense, DualShock 4 and 8BitDo lights, the Ultimate 2 roulette |
| [Haptic events](Haptic-events) | Vibration of modern controllers: a preset for each menu and frontend event |
| [Light guns](Light-guns) | The GunCon 2: driver, calibration, several guns, the screen flash, the gun in each emulator |
| [Wheels, LPT and quirks](Wheels-and-quirks) | Calibrating a wheel or pedals, parallel port joysticks, USB quirks, controllers in SDL |
| [Frontend controls](Frontend-controls) | The frontend's buttons, and the shortcuts to quit a game or open its menu |

## Setup > Joysticks

| Item | What it does |
| --- | --- |
| **Controllers / Arcade panel** | Map controllers (the eight player slots), keyboard encoder, LPT, haptics, lights; controller, player, kind, buttons ([Button mapping](Button-mapping)) |
| **Bluetooth** | Only with a Bluetooth adapter ([Bluetooth](Bluetooth)) |
| **Buttons layout** | Where the buttons of 1 to 5-button games go ([Button mapping](Button-mapping#buttons-layout-games-of-1-to-5-buttons)) |
| **GunCon 2** | Calibrate, screen flash, settings ([Light guns](Light-guns)) |
| **Calibrate wheel, pedals or analog stick** | ([Wheels, LPT and quirks](Wheels-and-quirks)) |
| **Controller light** | ([Controller light](Controller-light)) |
| **Haptic events** | ([Haptic events](Haptic-events)) |
| **LPT joysticks** | ([Wheels, LPT and quirks](Wheels-and-quirks#lpt-joysticks)) |

USB fixes are in **Setup > System > Quirks** ([Wheels, LPT and quirks](Wheels-and-quirks#quirks-usb-device-fixes)).

## In the games

- **Quit a game:** coin + Start held for a second. **The emulator's menu:** coin + button 1. **The FliperOS on-screen menu:** Start + Down ([Frontend controls](Frontend-controls#game-shortcuts)).
- **In the menus**, the controller is the keyboard ([Installed system](Installed-system#controller-in-the-menus)); **on the desktop**, it is the mouse ([Desktop and theme](Desktop#the-controller-as-a-mouse)).
- **In custom games** that only take the keyboard, the on-screen menu's **Controller configuration** maps buttons to keys ([Custom games](Custom-games#the-controller-as-a-keyboard)).

## Where sections moved

<a id="button-mapping-all-emulators"></a><a id="light-gun-guncon-2"></a><a id="guncon-2-light-gun"></a><a id="setup--system--quirks"></a><a id="controllers-in-sdl"></a>
This page used to hold every control. Button mapping is now on [Button mapping](Button-mapping), the GunCon 2 on [Light guns](Light-guns), Quirks and SDL on [Wheels, LPT and quirks](Wheels-and-quirks).

See also: [DIY hardware](DIY-hardware), [Latency](Latency).
