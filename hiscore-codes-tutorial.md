
There is a [complete tutorial using MAME here](https://highscore.mameworld.info/bellstut.htm).

Btw you can use any debugger you like to find codes, and i've added support for more rom naming formats. e.g.:
`````
nes,smb:  ; mame softlist rom name
nes,Super Mario Bros. (World):  ; nointro rom name
nes,Super Mario Bros. (W) [!]:  ; goodtools rom name
nes,crc32=d445f698:  ; rom crc32
@:maincpu,program,7d7,6,0,0,ff  ; same format of the MAME datfile: "@<cputag>,<addressspace>,<address>,<length>,<value to wait for in the first byte/word>,<value to wait for in the last byte/word>,<optional prefill>"
`````