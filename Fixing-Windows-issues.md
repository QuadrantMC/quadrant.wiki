# This page is dedicated to fixing common issues on Windows 10/11.
## The guides here are tested on Windows 11, but the same fixes should be applicable to Windows 10

* ### "Failed to apply modpack"
  - [Make sure that you enabled developer mode in your windows settings](https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development#activate-developer-mode)
  - Why is this required? Quadrant uses something called [symbolic links (or symlinks)](https://en.wikipedia.org/wiki/Symbolic_link#:~:text=In%20computing%2C%20a%20symbolic%20link,FreeBSD%2C%20Linux%2C%20and%20macOS.), they are required in order to let you modify contents of a modpack without duplicating the files in 2 different directories. Symlinks are very similar to shortcuts, with one big difference: apps don't see symlinks, for them a symlink to another directory is the same thing as a directory.

* ### The game doesn't launch
  - Make sure you're using the [Microsoft Store](https://www.xbox.com/en-US/games/store/minecraft-launcher/9PGW18NPBZV5) version of the Minecraft Launcher. The legacy Windows 7/8.1 launcher is not supported by Quadrant.
