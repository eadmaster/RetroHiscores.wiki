
## NES

 - Duck Hunt (`nes,duckhunt`)
 - Dr. Mario (`nes.drmario`) https://www.reddit.com/r/EmuDev/comments/8upo34/rom_hacking_how_to_find_where_is_the_score_stored/
 - Contra (`nes.contraj`)

## SNES

 - Axelay (`snes,axelay`)

## SMD

 - Thunder Force VI (`genesis.tf4`, `tf4j`)
 - Shinobi 3: Return of the Ninja Master (`genesis.shinobi3`)
 - Elemental Master (`genesis.elemast`)

TIP: for a quick-search in the MAME softlist use this: `messfind() { mame -listsoftware $1 | awk -v 'IGNORECASE=1' -v RS="<software" '/'"$2"'/ { print $0 }' | less ; }`
