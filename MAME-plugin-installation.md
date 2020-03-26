
# MAME ver. >= v0.220 (WIP)

[Pending MAME pull request](https://github.com/mamedev/mame/pull/6484).

 1. you only need to download the [latest datfile](https://raw.githubusercontent.com/eadmaster/console_hiscore/master/plugins/hiscore/console_hiscore.dat) and save it in the MAME `plugins/hiscore` folder.
 2. make sure `plugins` are enabled in you `mame.ini`;
 3. create an `hi` folder in `$HOME/.mame` if it does not exists;
 4. download some [sample hiscores](https://github.com/eadmaster/console_hiscore/tree/master/hi), copy them in the mame `hi` folder, and check if they are loading correctly.

TIP: you can run mame in verbose mode and check the console logs.

# MAME ver. <= v0.219

 1. download [this zip file](https://github.com/eadmaster/console_hiscore/archive/master.zip);
 2. extract the `plugins/hiscore` subfolder in your mame installation path (e.g. `/usr/share/games/mame/plugins` on Linux) and overwrite the existing files;
 3. continue from point 2. in the previous section.

# MAME ver. <= v0.192

These MAME versions have no lua scripting support, but you can still generate hiscores via debug scripts. Check [this python script](https://github.com/eadmaster/console_hiscore/blob/master/tools/mame_mkhiscoredebugscript.py).

# Hiscores location

Hiscore files (`*.hi`) are saved and loaded by default in the **current working dir from where mame is started**.
To change this path to a fixed location, you have to create a file named `hiscore.ini` in your mame `ini` user folder (`$HOME/.mame/ini`) with this contents:

````
hi_path       $HOME/.mame/hi
````

