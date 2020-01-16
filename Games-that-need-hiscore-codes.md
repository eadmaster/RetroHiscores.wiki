Contributions are welcomed since i am very slow at finding ram addresses, just send me a pull request on [this file](https://github.com/eadmaster/console_hiscore/blob/master/console_hiscore/console_hiscore.dat) + include an hiscore file sample in the [`hi` dir](https://github.com/eadmaster/console_hiscore/tree/master/hi), so i can quickly check that the code is working correctly.

Feel free to open an issue to request a game to be added into this list

## NES

 - ~~Super Mario Bros. (`nes,smb`)~~  done by Leezer
 - ~~Gun Nac (`nes,gunnac`)~~  done by eadmaster
 - Contra (`nes.contraj`) 
 - Super Contra (J)
 - Burai Fighter 
 - Final Mission (J) | S.C.A.T.: Special Cybernetic Attack Team | Action in New York
 - Summer Carnival '92 - Recca
 - Bucky O'Hare 
 - Matendouji | Conquest of the Crystal Palace
 - New Ghostbusters II (J)
 - Duck Hunt (`nes,duckhunt`)
 - Dr. Mario (`nes.drmario`) https://www.reddit.com/r/EmuDev/comments/8upo34/rom_hacking_how_to_find_where_is_the_score_stored/

## GB

 - ~~Tetris (gameboy,tetris)~~  done by Leezer


## SNES

 - ~~Axelay (`snes,axelay`)~~  done by eadmaster
 - ~~Choujikuu Yousai Macross - Scrambled Valkyrie (J)~~  done by eadmaster
 - Contra III - The Alien Wars 
 - Marchen Adventure Cotton 100%
 - Super Aleste | Space Megaforce


## PC Engine / TurboGrafx-16

 - Blazing Lazers | GunHed


## Sega Master System
 
 - Aleste
 - Power Strike 2 (E)
 - Fantasy Zone II - The Tears of Opa-Opa 
 - Maze Hunter 3D

## Game Gear

 - Fantasy Zone Gear
 - GG Aleste 2 - Power Strike II 


## Genesis

 - ~~Thunder Force III (`genesis,tf3`)~~  done by Leezer
 - Thunder Force VI (`genesis.tf4j`) | Lightening Force
 - Revenge of Shinobi, The 
 - Shadow Dancer - The Secret of Shinobi
 - Shinobi 3: Return of the Ninja Master (`genesis.shinobi3`)
 - Elemental Master (`genesis.elemast`)
 - Panorama Cotton 
 - Space Harrier II 
 - Trouble Shooter
 - Battle Mania - Dai Gin Jou
 - Streets of Rage
 - Super Fantasy Zone
 - Ranger-X

## Saturn

## Playstation

 - CyberSled
 - Valkire no Densetsu - Namco Museum Volume 5


TIP: for a quick-search in the MAME softlist use this bash function: `messfind() { mame -listsoftware $1 | awk -v 'IGNORECASE=1' -v RS="<software" '/'"$2"'/ { print $0 }' | less ; }`

