
>  Why savestates are bad for keeping my hiscores?

Because they are not portable across different emulators and may even break between different versions of the same emulator.

>  What is good about `.hi` hiscore files?

- they are emulator-agnostic (and often region-agnostic too);
- they take less space than savestates;
- they are easier to support and more reliable than savestates in most cases;
- in addition to hiscores, they can save extra stuff like settings, unlocked extras, game progress, etc.
- you can type in your old records with an hex editor (as a digital backup for paper and photos)

>  What is bad about `.hi` hiscore files?

- they need the correct RAM address(es) to be found for each game and stored in the [datfile](https://github.com/eadmaster/console_hiscore/blob/master/console_hiscore/console_hiscore.dat);
- they do not have any header and integrity check, so correct file naming must be kept for them to work properly.
- they could still break if the corresponding codes in the datfile are changed.

To address these issues see [my proposal for a new hiscore file format](https://github.com/eadmaster/console_hiscore/issues/1).

> What about Retroarch support?

I've written a [companion script](https://github.com/eadmaster/console_hiscore/blob/master/tools/retroarch_hiscore_companion.py) using the [Network Control Interface](https://docs.libretro.com/development/retroarch/network-control-interface/). If [a builtin lua interpreter is added in RA](https://github.com/libretro/RetroArch/issues/6454) then the MAME plugin could be ported.
As alternative you can try exporting hiscores from savestates with [this python script](https://github.com/eadmaster/console_hiscore/blob/master/tools/state2hi.py) (has limited compatibility with different emulators).

> What about flashcarts support?

Probably doable on flashcarts that have system RAM access like the sd2snes/FXPAK PRO and the Mega Everdrive.
However i think it is not worth asking until we have quite a bit of codes in the datfile, so [contribute finding them if interested](https://github.com/eadmaster/console_hiscore/wiki/Games-that-need-hiscore-codes).