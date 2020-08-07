Music in both Sonic Heroes and Shadow the Hedgehog is contained in looping ADX music files. Audio players such as vgmstream and [VLC](https://www.videolan.org/vlc/index.html) can play ADX files. In a custom Heroes stage mod, adding ADX with the proper names to the bgm folder under dvdroot is enough to the custom music to work ingame.

* [This page](https://gamebanana.com/tuts/13109) has a complete tutorial on creating custom ADX files which work on both Heroes and Shadow.
* [This page](https://gamebanana.com/tuts/13184) has a tutorial for Sonic Adventure 2, but the resulting ADX should work on Heroes and Shadow.
* [Smash Custom Music](https://smashcustommusic.net/) provides links to looping ADXs.

## CRI Filesystem Hook
If you are having issues with the song getting stuck on a certain part or not looping properly, it's possible that it's because your ADX file is bigger than the one you are trying to replace. This might happen with Heroes and the Stage Injector mod. If this happens, add `criware.filesystem.hook` to your mod's dependencies in the `ModConfig.json` file (the same way you add TONERR) as detailed in the [Mod Setup](Mod-Setup) page.