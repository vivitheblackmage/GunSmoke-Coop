# Gun.Smoke Co-op

A patch that turns Gun.Smoke for the NES into a game for one or two players at the same time. The patched game runs on a real NES, in emulators and on the MiSTer.

**Download** `Gun.Smoke.Co-op.ips` from the [Releases](../../releases) page. It works with any IPS patcher on any system.

**No game data is included.** The patch only contains its own code. Bring your own ROM.

<img width="485" alt="The title screen with 1 PLAYER and 2 PLAYERS" src="images/title.png" />
<img width="485" alt="Two players in the first stage" src="images/two-players.png" />

## Features

- The title screen has **1 PLAYER** and **2 PLAYERS** with a cursor. Up, down or SELECT moves it, START picks.
- With 1 PLAYER the game is the original.
- With 2 PLAYERS both players start together, each with **three lives**, and share one score.
- A player who is hit dies in place and is back a moment later. There is no black lives screen while the partner is still playing.
- Remaining lives are shown in the bottom corners: player 1 on the left, player 2 on the right.
- Out of lives? Type **A, B, B, A, START** on your controller to take a life from your partner, if they have one to spare.
- Upgrades bought in a shop go to both players. Each player picks their own weapon in their status window.
- Enemies and bosses aim at the nearest player.
- Friendly fire is off, and player 2 has colours of their own.

## How to patch

1. Check that your ROM is one of the two below, unmodified and with its 16-byte header. IPS does not check this for you.
2. Apply `Gun.Smoke.Co-op.ips` with an IPS patcher, such as Floating IPS (Flips), Lunar IPS or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
3. Play the new file.

| ROM | SHA-256 of the ROM without its 16-byte header |
|---|---|
| Gun.Smoke (USA) | `f39421a126f3b93caa37d6c3ed899840ddfd51b0587446ca459f72564aca1433` |
| Gun.Smoke (Europe), PAL | `f82e65b91b7ce609146bc8c3975f2c1780fe965c1208695892a2be2cb281616e` |

The same patch fits both: it writes only places where the two ROMs are the same.

The patch does not change the header. A European ROM keeps its own, so if your emulator runs it at 60 Hz (the music too fast), set the region to PAL.

## Known limits

- With two players, frames are heavier, and there are more slow frames than in the original.
- There is one horse. If both players ride, they share it.
- The lives display uses six sprites on one line. When both players stand at the very bottom, that line can have more than eight sprites, and the last ones disappear (the NES limit).
- The corner number counts the life being played, like the original's lives screen: 1 means the last life, 0 means out.
