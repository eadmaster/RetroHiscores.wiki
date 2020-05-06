
There is a [complete tutorial using MAME here](https://highscore.mameworld.info/bellstut.htm).

Btw you can use any debugger you like to find codes, and i've added support for more rom naming formats. e.g.:
`````
nes,smb:  ; mame softlist rom name
nes,Super Mario Bros. (World):  ; nointro rom name
nes,Super Mario Bros. (W) [!]:  ; goodtools rom name
nes,crc32=d445f698:  ; rom crc32
@:maincpu,program,7d7,6,0,0,ff  ; same format of the MAME datfile: "@<cputag>,<addressspace>,<address>,<length>,<value to wait for in the first byte/word>,<value to wait for in the last byte/word>,<optional prefill>"
; free comment here on the code, issues, etc.
`````

Tips:
 - to speedup the search try looking for address pointers in [RetroAchievements](http://retroachievements.org) and [GameHacking.org](https://gamehacking.org/).
 - for a quick lookup in the MAME softlist you can use this bash function: `messfind() { mame -listsoftware $1 | awk -v 'IGNORECASE=1' -v RS="<software" '/'"$2"'/ { print $0 }' | less ; }`