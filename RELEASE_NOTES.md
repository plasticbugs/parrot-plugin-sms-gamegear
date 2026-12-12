Changes since 0.2.12:

- Fixes 0.2.12, which had no memory left to start a game.
- Two players with any mix of controllers: the ColecoVision controllers in ports 1 and 2, and two USB pads.
- Hold Select (minus) on a USB pad and press R to make it player 2, or L to make it player 1. One pad is enough to be player 2.
- The Switch 2 Pro Controller works, plugged in with a cable.
- New USB pads work as soon as the cart's firmware knows them (firmware 1.17 and later), without a new version of this plugin.
- When the cart's light is turned off in the menu (firmware 1.18), it stays off while you play.
- Files stored on the card in more than 1,024 pieces open now.
- The READMEs suggest a /Game Gear folder for Game Gear games. Games still open from anywhere on the card.

It's made with SMS Plus by Charles MacDonald (GPL-2.0-or-later), its Pico port pico-smsplus by Frank Hoedemakers (GPL-3.0), the SG-1000 support from SMS Plus GX (GPL-2.0), the Z80 core by Juergen Buchmueller from MAME, TinyUSB (MIT) and OGX-Mini's Xbox pad drivers (MIT). The plugin is under the GPL-3.0. The README and THIRD-PARTY.md have the full credits.

Source: https://github.com/plasticbugs/parrot-plugin-sms-gamegear/tree/v0.3.1
