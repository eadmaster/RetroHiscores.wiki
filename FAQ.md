
>  Why savestates are bad for keeping my hiscores?

Because they are not portable across different emulators and may even break between different versions of the same emulator.

>  Why `.hi` hiscore files are better?

- they are emulator-agnostic;
- they take less space;
- easier to implement than full savestate support in most cases.

> What about Retroarch support?

I am considering porting the MAME plugin for Retroarch once [lua scripting is added](https://github.com/libretro/RetroArch/issues/6454).
In the meanwhile exporting hiscores with my [crappy python script](https://github.com/eadmaster/console_hiscore/blob/master/tools/state2hi.py) is the only way to go.
