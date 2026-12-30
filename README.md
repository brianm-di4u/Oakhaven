# Oakhaven

Oakhaven is a cozy fantasy adventure. You come home to a small woodland village, tend your garden, get to know your
neighbors and wake the old magic in your family.

**The game is still being made.** This repository only holds the files to download and their notes. It does not contain
the game's source.

## Download

Get the setup file from the [Releases page](../../releases). The full game will come later; there is no
date yet.

See pictures and more about the game on [Oakhaven's page](https://www.hsargames.com/downloads/oakhaven/).

## What is in the demo

- The beginning of the story: your cottage, your garden and the village
- The whole Blooming Meadows, about 13 days in the game
- The whole Ancient Forest, with its Elder, its own Guardian and Light magic
- The whole of Dreamer's Lake, with its Elder, its own Guardian and Dream magic
- The whole of the Frozen Mountains, with snow, their Elder, their own Guardian and Frost magic
- The whole of the Golden Dunes, with their Elder, their own Guardian and Fire magic
- The Crystal Caverns, the Haunted Marshes and the Mushroom Wilds, each with its Elder and its own Guardian
- The answer to the mystery, and a supper on the village square at the end
- Seasons that change the village, with autumn leaves, bare winter trees and snow
- Hens, a goat and a sheep to care for, and furniture for your cottage

All eight regions are open and the mystery has its answer. The game is still being made.

## What your PC needs

- Windows 10 or 11, 64-bit
- A graphics card with DirectX 12 and Shader Model 6.6. So far the demo has only been tried on an NVIDIA RTX 5060 with 8 GB.
- About 2.5 GB of free space
- Keyboard and mouse, or a gamepad

There is no version for phones, tablets, Mac or the browser.

## Install

1. Download the setup file from the [Releases page](../../releases).
2. Check it (see below), then open it and choose **Install**. It installs for you only and does not ask for an administrator.
3. Choose **Play**. The first start takes a few minutes while the game gets ready for your PC. After that it starts quickly.

**Windows may stop you once.** The setup file is not signed yet, so Windows does not know who made it and may say that it
protected your PC. If you downloaded the file from this repository and its checksum matches, choose **More info**, then
**Run anyway**. If you are unsure, choose **Don't run**. Please leave your virus protection on.

**If Windows asks about the firewall, choose Cancel.** The game needs no network. The question comes from a measuring tool
in this test version.

If the picture stutters, choose **Settings**, **Graphics**, **Adjust to this computer** in the game, or start **Oakhaven Demo
(lighter graphics)** from the Start menu.

To update from an earlier demo, close the game, open the new setup file and choose **Install**. Your saved games stay.

To remove the demo, open Windows **Settings**, then **Apps**, and choose **Oakhaven Demo**. Your saved games stay in the folder.

## Check the download

Every release lists the SHA-256 checksum of its files. To compare it, open PowerShell in your download folder and run this
with the name of the file you downloaded:

```powershell
Get-FileHash .\Oakhaven-Demo-Setup-2026-12-30.exe -Algorithm SHA256
```

The long value must be the same as the one in the release. Capital and small letters do not matter. If it differs, delete
the file and download it again.

## License

All rights reserved. Everyone may download and play the demo for free, but not sell it, change it or pass it on. See
[LICENSE](LICENSE).

## More

- [Feedback form](https://www.hsargames.com/feedback/)
- [Third-party notices](THIRD-PARTY-NOTICES.md)
- [How a new version is published](PUBLISHING.md)
