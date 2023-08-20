This page is a WIP, it's not complete

# Requirements
**For the model:**
* [MagicaVoxel](https://github.com/ephtracy/ephtracy.github.io/releases/download/0.99.7/MagicaVoxel-0.99.7.1-win64.zip)
* [vox2png]() - Download the .zip file and extract it somewhere
* [Codeblocks](https://www.fosshub.com/Code-Blocks.html?dwl=codeblocks-20.03mingw-setup.exe) (Download "including compiler") or any other GCC Compiler

# Understanding how the weapon model works
There is no model, that's right, you've been fooled all this time, it's just a bunch of sprites stacked on top of each other!

For example, if you open **oChunksArm**, you will see that there's only around 10 sprites inside it.

![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/d0187ba7-becf-4621-9809-e37af82740ef)

But if you stack and tilt them, you will see that it looks vaguely similar to how it looks ingame

![chunky](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/5b3a6946-1d5d-409c-af80-cc8e21500a74)
![Screenshot_1](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/94f95073-ddc4-41f0-aa44-f9d36acc457d)

The game loads the sprites and turn them into cubes, then stack them on top of each other, they're not loaded as an actual 3D model, but get turned into one in-game!
