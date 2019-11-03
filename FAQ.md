# Frequently Asked Questions
Over the months, people have asked many questions about Satisfactory modding and SML. Here's the most common ones and their answers.
### When I open Satisfactory, the console window pops up for a bit, but then closes. How can I fix this?
1. Try killing the Epic launcher in task manager. Make sure to kill it in the background tasks section as well, then run Satisfactory.
2. If the Epic launcher is telling you to download or back up your save files, make sure to choose an option: Satisfactory won't load otherwise. If it still doesn't work, then remove SML, download or back up your saves, then reinstall SML.
3. If all else fails, open cmd, go to the Win64 folder location or make a batch file there and run this: `FactoryGame-Win64-Shipping.exe -EpicPortal` to force the game into offline mode. NOTE: You won't have your items if you play while running this because it forces the game into running offline; you have to kill your old body to get your stuff back.

### How do I update SML?
Delete your old xinput1_3.dll file first. Then go to the releases page, grab the latest version, and download it to the same place. Easy!

### How do I make the console go away?
Go to the place where you installed SML, and open the file `SatisfactoryModLoader.cfg` with notepad or any text editor. Then, edit the line that says `"Console": true,` and change it to `"Console": false,`. Make sure you don't change anything else other than `true` to `false`. If you want to know what everything does in depth, take a look at the [Config Reference](https://github.com/satisfactorymodding/SatisfactoryModLoader/wiki/Configs).

### How do I delete SML?
Just remove the `xinput1_3.dll` file from the Win64 folder and no mods should get loaded. If you want to delete all the mod files too, delete the `mods` and `coremods` folders, delete the files `SatisfactoryModLoader.cfg`, `SatisfactoryModLoader.log`, and delete everything in the paks folder except `FactoryGame-WindowsNoEditor.pak` and `FactoryGame-WindowsNoEditor.sig`. Alternatively you can just reinstall satisfactory to make it easier on yourself :D

### What the hell is SID_p.pak ?????
It's short for Satisfactory Item Dictionary, a mod that some other mods need. Get it from here: https://ficsit.app/mod/CkUs5KM9ShwVfr.

### Do mods work in multiplayer?
Some of them do. Only the host needs SML installed, but everyone needs the mods installed. You may get crashes because multiplayer isn't fully supported yet.