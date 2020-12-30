
# MAME ver. >= v0.227 (after the [Lua API overhaul](https://www.mamedev.org/?p=491))

No updated plugin currently

# MAME ver. <= v0.226

 1. Download [this archive](https://github.com/eadmaster/console_hiscore/archive/master.zip), and extract `console_hiscore-master/mame_plugins/console_hiscore_pre227` in the MAME `plugins` folder. Then rename `console_hiscore_pre227` as `console_hiscore`.
 2. extract `console_hiscore-master/console_hiscore.dat` in the `plugins/console_hiscore` folder.
 3. make sure `plugins` are enabled in you `mame.ini` and add this line in `plugin.ini`: `console_hiscore                   1`.
 4. create an `hi` folder in `$HOME/.mame` if it does not exists;
 5. download some [sample hiscores](https://github.com/eadmaster/console_hiscore/tree/master/hi), copy them in the mame `hi` folder, and check if they are loading correctly.

TIP: you can run mame in verbose mode and check the console logs for errors.

# MAME ver. <= v0.192

These MAME versions have no lua scripting support, but you can still generate hiscores via debug scripts. Check [this python script](https://github.com/eadmaster/console_hiscore/blob/master/tools/mame_mkhiscoredebugscript.py).

# Hiscores location

Hiscore files (`*.hi`) are saved and loaded by default in the **current working dir from where mame is started**.
To change this path to a fixed location, you have to create a file named `hiscore.ini` in your mame `ini` user folder (`$HOME/.mame/ini`) with this contents:

````
hi_path       $HOME/.mame/hi
````

[Old pending MAME pull request](https://github.com/mamedev/mame/pull/6484).