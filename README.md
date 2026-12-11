# Neighbours from Hell on New 3DS

I’m porting Neighbours from Hell to New Nintendo 3DS XL. The first episode, The First Trick, cleared with all four pranks and a 97% rating in one Azahar run. I reopened the save and confirmed TV Afternoon was still unlocked. **No public build yet.**

[![Watch Neighbours from Hell running on a New 3DS XL](https://i.ytimg.com/vi/M2wVoIMbH0w/maxresdefault.jpg)](https://youtu.be/M2wVoIMbH0w)

## Controls and room data

Move Woody with the Circle Pad and use the lower screen for his inventory and the episode timer. Hold L or R to look around while Woody stays put. The ARM runtime reads room data from [Neighbours from Hell Compilation on Steam](https://store.steampowered.com/app/260750/Neighbours_from_Hell_Compilation/).

## On the handheld

Testing on the XL exposed door transitions where Woody disappeared for too long. I’m working through TV Afternoon next, including the laxative beer and bathroom pranks.

## Azahar screenshots

| The microwave prank | The episode result |
| --- | --- |
| ![The microwave reaction on top and the inventory below](screenshots/microwave-prank.jpg) | ![The First Trick cleared with a 97 percent rating](screenshots/first-trick-result.jpg) |

## Tools and credits

Built with [devkitARM](https://devkitpro.org/), [libctru](https://github.com/devkitPro/libctru), [citro3d](https://github.com/devkitPro/citro3d), [citro2d](https://github.com/devkitPro/citro2d) and [tex3ds](https://github.com/devkitPro/tex3ds), packaged with [makerom](https://github.com/3DSGuy/Project_CTR) and [bannertool](https://github.com/carstene1ns/3ds-bannertool), and tested in [Azahar](https://azahar-emu.org/) and on a New 3DS XL. I use [Ghidra](https://ghidra-sre.org/) for reverse engineering. Development uses an AI-assisted pipeline with [Claude Code](https://claude.com/claude-code).

- [OpenNFH](https://github.com/Spaydis/OpenNFH) by Spaydis: a clean-room runtime I used as a behaviour reference. No code is shared.
- [Neighbours from Hell PSP](https://github.com/dntrnk/Neighbours-from-Hell-PSP) by dntrnk: a PSP recreation I used as a lead. No code or assets are shared.
- [NFH Archiver](https://github.com/darkn-ess/NFH-archiver) by darkn-ess: a tool for the game’s `.bnd` archives.

Use **Watch → All Activity** on GitHub to get updates.

[Neighbours from Hell on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=neighbours) · [tsvetanski.com](https://www.tsvetanski.com/)
