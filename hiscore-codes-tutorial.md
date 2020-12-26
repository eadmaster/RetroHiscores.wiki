
example datfile entry:
`````
nes,smb:  ; mame softlist rom name
nes,Super Mario Bros. (World):  ; nointro rom name
nes,Super Mario Bros. (W) [!]:  ; goodtools rom name
nes,crc32=d445f698:  ; rom crc32
@:maincpu,program,7d7,6,0,0,ff  ; same format of the MAME datfile: "@<cputag>,<addressspace>,<address>,<length>,<value to wait for in the first byte/word>,<value to wait for in the last byte/word>,<optional prefill>"
; free comment here on the code, issues, etc.
`````
You can find the memory address and length with the way you prefer here i will suggest the quickest one i am using currently.

Tips:
 - to speedup the search try looking for addresses in [GameHacking.org](https://gamehacking.org/) and [RetroAchievements](http://retroachievements.org).
 - for a quick lookup in the MAME softlist you can use this bash function: `messfind() { mame -listsoftware $1 | awk -v 'IGNORECASE=1' -v RS="<software" '/'"$2"'/ { print $0 }' | less ; }`


# Searching codes

requirements:
 1. a savestate of the game you want to add with the hiscore beaten (to minimize incorrect matches start a new game and make sure the hiscore is still in memory)
 2. a screenshot of the actual hiscore
 3. an hex editor or [sfk](https://sourceforge.net/projects/swissfileknife/)
 4. [my state2hi script](https://github.com/eadmaster/console_hiscore/blob/master/tools/state2hi.py)

walkthrough:
 1. extract a 1:1 RAW memory dump from the savestate with `STATE2HI_DEBUG=1  python state2hi.py AnyGame.state` ()
 2. an `AnyGame.state.mem` file will be created, open with an hex editor
 3. open the hiscore screenshot and try searching for the numeric value as hex digits, or run from the cmdline: `sfk hexfind "AnyGame.state.mem" -bin "/01234567/"` (you may need to add a `0` in front of the string in order to have an even number of digits, or to remove the trailing zeroes which are often not stored).
 4. if there are no matches try converting the hiscore value from a decimal to an hex base. You can use your system calculator app or `sfk hex 01234567`. Try searching this new value in the memory dump again.
 5. if there are no matches try again adding or removing some trailing zeroes.


= See also =

[Old MAME guide here](https://highscore.mameworld.info/bellstut.htm).


