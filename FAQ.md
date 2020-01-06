
>  Why savestates are bad for keeping my hiscores?

Because they are not portable across different emulators and may even break between different versions of the same emulator.

>  Why `.hi` hiscore files are better?

- they are emulator-agnostic (and often region-agnostic too);
- they take less space;
- they are easier to support and more reliable than savestates in most cases;
- in addition to hiscores, they could save extra stuff like settings, unlocked extras, game progress, etc.

>  Why `.hi` hiscore files are worse?

- they need the correct RAM address(es) to be found for each game and stored in the [datfile](https://github.com/eadmaster/console_hiscore/blob/master/console_hiscore/console_hiscore.dat);
- they do not have any header and integrity check, so correct file naming must be kept for them to work properly (this could be changed in the future).

> What about Retroarch support?

I am considering porting the MAME plugin to Retroarch once [lua scripting is added](https://github.com/libretro/RetroArch/issues/6454).
In the meanwhile exporting hiscores with my [crappy python script](https://github.com/eadmaster/console_hiscore/blob/master/tools/state2hi.py) is the only way to go.
