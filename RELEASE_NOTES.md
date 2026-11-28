Changes since 0.2.8:

- Fixes stray tiles and wrong border colours on consoles without the Super Game Module. The cart now answers the console on time while the emulator is busy.
- If the console reads a wrong byte from the cart, the stray tiles or wrong border colour it causes now clear up by themselves in about half a second (a second or two in the busiest games). Before, a wrong border colour could stay until you left the game.
- With scrolling by tiles (keypad 0), the background no longer jumps 8 pixels when a game shakes the screen a little, as Bust-A-Move does before the ceiling drops. Sprites that the game moves with the shake still move a few pixels.
- After RESET, the menu's note ends with three counts from the cart's bus loop (p, s and h) instead of the RAM left. They help compare one cart or console with another.
