# SMS & Game Gear

This plugin plays Sega Master System and Game Gear games on the ColecoVision. It plays SG-1000 games too.

## Setup

Copy `SMS.CVP` into the `/PLUGINS` folder on the card. Put your `.sms` and `.sg` files in `/SMS` and your `.gg` files in `/Game Gear`, or anywhere else on the card. Pick one in the menu to play it.

USB pads need a powered hub on the cart's USB port, because the cart can't power them. A Switch Pro Controller or a plain HID pad works.

## Controls

On the ColecoVision controller:

- The joystick is the D-pad.
- Left fire is button 1, and right fire is button 2.
- Keypad # is Pause. On a Game Gear game it's Start.
- Keypad 0 switches between smooth scrolling and scrolling by tiles.
- Keypad 1 switches the background between the game's colors, gray, and off.
- Keypad 3 squeezes a tall picture to fit, and back.
- Hold keypad 7 for a second to save a state, or 9 to load it.
- The controller in port 2 has the joystick, the fire buttons and #. The other keys are on port 1.
- Press RESET on the console to go back to the menu, or hold both fire buttons and \* for 2 seconds (Select and Start on a USB pad).

On a USB pad:

- The D-pad or the left stick is the D-pad.
- The bottom face button is button 1, and the right one is button 2.
- Plus is Pause, or Start on a Game Gear game.
- R switches the scrolling, and L switches the background.
- Hold ZL for a second to save a state, or ZR to load it.

## Two players

- Player 1 has the ColecoVision controller in port 1, or the first USB pad.
- Player 2 has the controller in port 2, or the second USB pad. Any mix works.
- To make a USB pad player 2, hold Select (minus) on it and press R. To make it player 1, hold Select and press L. The other pad becomes the other player. With only one pad, this lets one person use the pad and the other a ColecoVision controller.

## Saves

- Battery saves go next to the game, with the same name, so `Phantasy Star.sms` saves to `Phantasy Star.sav`. The cart writes them as the game changes them and when you press RESET.
- A save state holds the whole console. It goes next to the game as a `.state` file, one for each game.
- While you hold 7 or 9, the border turns yellow. Then it turns green when the state is saved, cyan when it's loaded, or red if it didn't work.

## Notes

- A few Master System games by Codemasters draw 224 lines: Micro Machines, Cosmic Spacehead and the Dizzy games. The TV shows the middle 192. Keypad 3 squeezes all 224 in, by leaving out one line in seven. It changes nothing in other games.
- There's no FM sound, so games play their regular music instead.
- Game Gear stereo, the Light Phaser, paddles, the Sports Pad and 3-D glasses aren't supported.

## Credits

- SMS Plus by Charles MacDonald, under the GPL-2.0-or-later.
- pico-smsplus, the Pico port by Frank Hoedemakers, under the GPL-3.0. The source used here is at https://github.com/PicoPlus-devel/pico-smsplus
- SG-1000 support (tms.c) from SMS Plus GX, under the GPL-2.0.
- The Z80 core by Juergen Buchmueller, from MAME, free for non-commercial use.
- TinyUSB by Ha Thach, under the MIT license. The source is at https://github.com/hathach/tinyusb
- OGX-Mini's Xbox pad drivers by wiredOpposite, OpenStickCommunity, Jason Skuby and Ryan Wendland, under the MIT license. The source is at https://github.com/wiredopposite/OGX-Mini
- The plugin itself is by Parrot Cart. As a whole it's under the GPL-3.0, and it's free. Its full source is linked next to its download.

Sega Master System, Game Gear and SG-1000 are trademarks of their owners. This plugin isn't made or approved by them.

## Build it yourself

You need the Raspberry Pi Pico SDK 2.1.1, an Arm GNU toolchain, CMake,
Ninja, Python 3, sjasmplus and picotool. Releases are built with the Arm
GNU Toolchain 9-2019-q4 (GCC 9.2.1) and picotool 2.3.1. With those you get
the same file, byte for byte.

```sh
cmake -B build -G Ninja -DPICO_SDK_PATH=$HOME/pico-sdk
ninja -C build
```

This makes `build/SMS.CVP`. Copy it into the `/PLUGINS` folder on the card.

On Ubuntu, `tools/ci/setup.sh` installs the same tools that GitHub uses to
build each release.

`CART-README.md` is the text the cart shows on the plugin's page. It is
the start of this README.

## License

The plugin is under the GNU GPL, version 3 (`LICENSE`). `THIRD-PARTY.md`
lists the parts that came from elsewhere, and their licenses.
