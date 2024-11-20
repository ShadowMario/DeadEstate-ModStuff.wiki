This page is a WIP, it's not complete

# Requirements
**For the model:**
* [MagicaVoxel](https://github.com/ephtracy/ephtracy.github.io/releases/download/0.99.7/MagicaVoxel-0.99.7.1-win64.zip)
* [vox2png](https://github.com/jemisa/vox2png) - Download the .zip file and extract it somewhere
* [Codeblocks](https://www.fosshub.com/Code-Blocks.html?dwl=codeblocks-20.03mingw-setup.exe) (Download "including compiler") or any other GCC Compiler

____________
# Understanding how the weapon model works
There is no model, that's right, you've been fooled all this time, it's just a bunch of sprites stacked on top of each other!

For example, if you open **oChunksArm**, you will see that there's only around 10 sprites inside it.

![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/d0187ba7-becf-4621-9809-e37af82740ef)

But if you stack and tilt them, you will see that it looks vaguely similar to how it looks ingame

![chunky](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/5b3a6946-1d5d-409c-af80-cc8e21500a74)
![Screenshot_1](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/94f95073-ddc4-41f0-aa44-f9d36acc457d)

The game loads the sprites and turn them into cubes, then stack them on top of each other, they're not loaded as an actual 3D model, but get turned into one in-game!

Thankfully, you won't need to know much about what I just told you, I just thought it would be cool to explain it, with **MagicaVoxel**, **Vox2Png** and my Script, it will do all of the model import job for you!

____________
# Importing the Model
Save your MagicaVoxel model project on the same folder as Vox2Png
<br> ![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/524586c4-f1d9-487a-92e2-a7fdc318792f)

Once saved, you have to keep in mind these numbers up there, as we're gonna use them!
<br> ![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/b11e6327-5913-4fab-9a06-72bc549ba07d)

Then open a terminal/command prompt inside vox2png folder and run `./vox2png input.vox output.png`

Assuming you installed my Scripts, open `Scripts > Dead Estate > Weapon Scripts > PNGtoWeaponSprites.csx` and select your output.png file.

![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/f273c4eb-ce40-4bb1-8670-68a9d5a5cbc1)

On the first window opened, set it to the numbers I told you to keep in mind.

After that give your Weapon model/sprite a name and voi-la!! Half-way done.

____________
# Creating the Game Object

![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/e5dbae0d-dee5-4248-ba64-7de0c6e50b49)

1. Create the Game Object.
2. Drag and drop into `Sprite`, the sprite created using my Script (Found inside `Sprites` group).
3. Check the `Persistent` box.
4. Drag and drop into `Parent`, the Game Object parent for your weapon, this can be either the `gun` game object or another existing weapon Game object (ex: `oChunksArm`, `handGun`, etc.), if you want to use another weapon as a base for your custom weapon.
5. You will most likely want to create atleast `PreCreate` and `Create` Codes for your weapon:
<br> ![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/0cf700e2-8182-499d-9ad3-93f18020ce97)
<br> After that implement the Codes to your Game Object by drag-and-dropping: 
<br> ![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/df25da27-fd5d-4dd4-96aa-272ac367580b)
6. Open code `gml_GlobalScript_scrWeapons` and add your weapon to the list, [check this page to understand how to use `createWeapon`](https://github.com/ShadowMario/DeadEstate-ModStuff/wiki/Weapons-Data#createweapon-function), and unless you want to replace an existing weapon, make your custom weapon use 150 or more on value `number` (1st argument).

I highly suggest you to copy-and-paste code from other weapons and THEN edit it.

____________
# In-Game Testing

The easiest way I could find to test a Weapon so far, is to simply change Jeff's default weapon with all curses disabled.

Open Code `gml_Object_trucker_PreCreate_0`, then just change `defaultGun` value to whatever is your Weapon's Game Object name, UndertaleModTool will automatically change to its ID.

![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/8400caf9-2794-4ea1-8d54-d51de1ea66b8)

This is how my model looks in-game by the way!

![image](https://github.com/ShadowMario/DeadEstate-ModStuff/assets/44785097/d04d750d-82db-4b1b-9c37-c433a1208d86)

____________
# FAQ
### Q: "My Weapon is weirdly offset!"
A: On your weapon's PreCreate code, add `offsetFromPlayer = <number here>;`, this will allow you to make the weapon stay closer/farther from your character.