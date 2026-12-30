# Shadowrun (Genesis) bug fix and rebalance patcher

**Beta.** Bug fixes and optional balance changes for Shadowrun (Sega Genesis, USA, 1994). You choose which ones you want.

**Open the patcher: https://tickenest.github.io/shadowrun-genesis-bugfix-rebalance-patcher/**

It runs in your browser, and your ROM is never uploaded. You can also download `index.html` and open it offline.

## Dead on Paper, a new game

The same page can also turn your Shadowrun ROM into **Dead on Paper**: a complete new story with its own cast and three endings. You were dead for eleven minutes, and now somebody is using your name. You don't need to know the original.

Load your ROM, pick "Dead on Paper" and press "Make Dead on Paper". It's ready to play as designed. Its settings are optional, and few players need them. It has its own saves, and the ROM is 4 MB, twice the original's size. The story hasn't yet been played from start to finish without test shortcuts, so reports are very welcome.

Prefer your own patching program? [Dead-on-Paper-v1.0.bps](Dead-on-Paper-v1.0.bps) makes the same game, without the settings. It needs the plain 2 MB ROM described below, not an `.smd` dump or a ROM that's already patched. To change settings afterwards, load the finished game on the page.

## What you need

Your own copy of Shadowrun (USA). **No ROM is included here, so please don't ask for one or share one.** The original is 2,097,152 bytes:

- CRC32 `FBB92909`
- SHA-1 `a06a281d39e845bff446a541b2ff48e1d93143c2`

## How to use it

1. Choose your ROM. An `.smd` dump works too. Leave "Which game?" on Shadowrun.
2. Start from "Recommended", then add what you like with the "+" buttons, the "I want to…" list, or by ticking changes yourself. Many changes have numbers you can adjust.
3. Press "Patch and download".

To change your mind later, load the patched ROM again: the patcher finds what's in it. "None" gives back the original game.

## What it changes

- **Bug fixes,** from Invisibility that did nothing against guns to programs that kept running after you left the Matrix.
- **The early streets:** better jobs from Gunderson, more for your trouble from Reed and Strouther, and treasure in the abandoned buildings.
- **Corporate buildings:** locked safes with each corporation's own loot, passkeys that stop at level 3, raids with no job in hand, a database terminal that names the package's floor, shorter alarms, and karma for opening locks with Electronics.
- **The Matrix:** a new Decker who is good at decking, and optional changes to the A, B and C buttons, Smoke, Medic, Tar, karma and file prices, new maps for its systems, and more help from the Matrix inside corporate buildings.
- **The game's own numbers:** set prices, weapons, armor, spells, job pay and enemies yourself. Every number is the original's until you change it.

"Recommended" turns on nearly all the bug fixes, Defragged's balance changes, most of the Matrix changes, hired runners who shoot from farther away, and a faster start: no SEGA and FASA screens, and a quicker title. Three more buttons add to whatever is ticked: "+ Early street balance" the jobs and the treasure, "+ Early Matrix balance" the better Deckers, and "+ Game balance" the corporate buildings' changes. If you're not sure what you want, open the patcher's "I want to…" list: it names the changes for each aim and adds them for you. [CHANGES.md](CHANGES.md) explains every one.

## Getting started in the game

- Before your first gang fight, hire Ricky at the Jackal's Lantern in Redmond or buy a Predator pistol. In our tests either one helped every starting character a lot.
- Playing the Gator Shaman? Cast Rockskin first, then attack with Mana Zap. Rockskin uses up a fetish, and Mana Zap costs nothing.

## It's a beta

- It has been tested in an emulator, not on a real console.
- Not every combination has been played. Keep your original ROM and a copy of your save.
- Use the game's own saves when you change ROMs, not emulator save states.

Found a problem? Open an issue and say what happened, where you were, and which changes you had on. "Copy list" in the patcher gives you the list for a patched ROM.

## Credits

- The [Shadowrun disassembly and call tree](https://rudosteiner.neocities.org/sr-tree.html) by rudosteiner, which this is built on.
- [Shadowrun Defragged](https://github.com/benfoxworthy/shadowrun-defragged) by Ben Foxworthy. Many of the bug fixes and some balance options are ported from it. They're marked in the patcher.
- The Macroassembler AS by Alfred Arnold.
- Developed with the help of Claude, Anthropic's AI.

See [THIRD_PARTY.md](THIRD_PARTY.md) for licenses. This is an unofficial fan project, not connected with Sega, BlueSky Software or Shadowrun's rights holders.
