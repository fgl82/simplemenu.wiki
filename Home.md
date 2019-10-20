# Simple Menu
Simple launcher for the new bittboy.

Note: for RG-300, TA = A, A = B, B = X and TB = Y.

Controls:

- TB: switch between menu and screenshot modes.
- TA: launch game.
- B, outside of favorites: adds a game to favorites.
- B, inside the favorites section: removes the game from favorites.
- Left: previous 10 games.
- Right: next 10 games.
- Up: previous game.
- Down: next game.
- A: hotkey (hold)
  - +Left: previous section.
  - +Right: next section.
  - +Up: previous letter.
  - +Down: next letter.
  - +Select: random select. Can be used in screenshot mode, shuffling screenshots while it selects the rom, as a nice side effect.
  - +TB: deletes the current rom WITHOUT ASKING FOR CONFIRMATION.
- If on Pocket Go or RG300, L and R can be used in place of A+LEFT and A+RIGHT to do a quick switch with no logo.
- R: go into or exit the favorites screen.
- Start: cycle through overclocking, underclocking and normal.
- Select+Start: shut down.

Notes:
- Screen captures should be inside the rom folder, have the same name as their companion rom and the "png" extension.
- Additional sections can be added, manually, in the config file. The numbers near the end of each line are the colors of the header background, header text, body background, body text, highlighted text background and highlighted text foreground, expressed in RGB form (3 numbers for each color).
- Don't delete or modify the Scripts or Favorites (9999 in 1) sections; that will definitely break it.
- Favorites are saved, if they were changed, both when launching a game or quitting the menu.