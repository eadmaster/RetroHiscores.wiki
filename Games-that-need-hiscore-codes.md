There are 3 kind of games:
1. games with records/top/hiscores keeping and viewing logic + builtin save support for them (e.g. SNES F-Zero)
2. games with hiscores keeping and viewing logic, but no builtin save support, so they are lost once the machine is powered off (like NES Super Mario Bros and the others in this list)
3. games with no native hiscores keeping and viewing logic, which only keeps the score of the current session (like NES Super Mario Bros 3)

**Actually i am only interested in games of the 2nd kind.**

Btw adding support for hiscore keeping to games of the 3rd kind is totally doable, so i am opening an [issue for that](https://github.com/eadmaster/console_hiscore/issues/2).

Contributions are welcomed since i am very slow at finding new codes, just send me a pull request on [this file](https://github.com/eadmaster/console_hiscore/blob/master/plugins/hiscore/console_hiscore.dat) + include an hiscore file sample in the [`hi` dir](https://github.com/eadmaster/console_hiscore/tree/master/hi), so i can quickly check that the codes are working correctly.

If you don't know how to use git feel free to open an [issue here](https://github.com/eadmaster/console_hiscore/issues), but merging will take more time this way.

TIP1: A tutorial on the [hiscore datfile format is here](https://github.com/eadmaster/console_hiscore/wiki/hiscore-codes-tutorial).

TIP2: to speedup the search try looking for address pointers in [RetroAchievements](http://retroachievements.org) and [GameHacking.org](https://gamehacking.org/).

TIP3: for a quick-search in the MAME softlist use this bash function: `messfind() { mame -listsoftware $1 | awk -v 'IGNORECASE=1' -v RS="<software" '/'"$2"'/ { print $0 }' | less ; }`


## NES

 - ~~Super Mario Bros. (`nes,smb`)~~  done by Leezer & eadmaster
 - ~~Gun Nac (`nes,gunnac`)~~  done by eadmaster, TODO: add options
 - Adventures of Dino Riki, The (U) | Shin Jinrui: The New Type  (J)
 - ~~Banana Prince~~ done by KorobonFan, to be merged
 - Contra (`nes.contraj`)   http://retroachievements.org/game/1447
 - Super Contra (J), Super C  http://retroachievements.org/Game/1989
 - Burai Fighter 
 - Final Mission (J) | S.C.A.T.: Special Cybernetic Attack Team | Action in New York
 - Summer Carnival '92 - Recca
 - ~~Bucky O'Hare~~ done by KorobonFan, TODO: fix overwriting
 - ~~Matendouji | Conquest of the Crystal Palace~~ done by KorobonFan
 - ~~New Ghostbusters II (J)~~  done by eadmaster
 - Balloon Fight
 - Daiku no Gen San | Hammerin' Harry
 - Dr. Mario (`nes.drmario`) https://www.reddit.com/r/EmuDev/comments/8upo34/rom_hacking_how_to_find_where_is_the_score_stored/
 - Double Dragon (U)
 - Double Dragon II - The Revenge (U) (PRG0) [!]
 - Duck Hunt (`nes,duckhunt`)
 - Felix the Cat (U)
 - Ganbare Goemon! - Karakuri Douchuu (J)
 - Ghosts'n Goblins 
 - ~~Hudson's Adventure Island II  (top score shown during the demo)~~ done by KorobonFan & eadmaster
 - ~~Hudson's Adventure Island III  (top score shown during the demo)~~ done by KorobonFan, to be merged
 - Takahashi Meijin no Bugutte Honey (J)
 - Tokkyuu Shirei | Solbrain | Shatterhand (U) (hiscore shown when dying)
 - Robocco Wars
 - TwinBee 3 - Poko Poko Dai Maou (J)
 - Zombie Nation 

 - ~~Mad City (J) | Adventures of Bayou Billy (U)~~ done by KorobonFan, to be merged


## FDS

 - Tobidase Daisakusen | 3D Battles of World Runner

## GB

 - ~~Tetris (gameboy,tetris)~~  done by Leezer
 - Castlevania Adventure
 - Motocross Maniacs | Bikers - Konami GB Collection Vol.3 (E) [C][!]
 - Lucky Monkey | Spanky's Quest (U)
 - Bubble Ghost
 - SolarStriker
 

## SNES

 - ~~Axelay (`snes,axelay`)~~  done by eadmaster, TODO: add options
 - Bio Metal | BioMetal  http://retroachievements.org/game/434
 - Blazeon
 - ~~Choujikuu Yousai Macross - Scrambled Valkyrie (J)~~  done by eadmaster, TODO: add options
 - Contra III - The Alien Wars  http://retroachievements.org/game/344
 - Darius Force (J) | Super Nova (U)  http://retroachievements.org/game/1223
 - Darius Twin (U)  http://retroachievements.org/achievement/27242
 - Final Fight
 - Final Fight 2  http://retroachievements.org/achievement/1059
 - Gradius III
 - Gokujou Parodius
 - Joe & Mac
 - ~~Marchen Adventure Cotton 100%~~  done by eadmaster, TODO: add options
 - Ninja Warriors Again, The (J)
 - Parodius Da
 - Phalanx - The Enforce Fighter A-144
 - Street Fighter II The World Warrior
 - Sunset Riders
 - Super Aleste | Space Megaforce  http://retroachievements.org/achievement/44863
 - Super Earth Defense Force  http://retroachievements.org/achievement/41382
 - Super R-Type
 - Sword Maniac | X-Kaliber 2097
 - Undercover Cops

## GBA

 - Pocky & Rocky with Becky (U) | Kiki Kaikai Advance (J)

## PC Engine / TurboGrafx-16

 - Blazing Lazers | GunHed  http://retroachievements.org/Game/2274
 - Bikkuriman World (J)
 - Gradius (J)
 - Kiki Kaikai (J)
 - Mr. Heli no Daibouken
 - Salamander (J)

## Sega Master System
 
 - Action Fighter
 - Aleste
 - Alex Kidd in Shinobi World
 - Bomber Raid
 - Fantasy Zone: The Maze | Opa Opa
 - Fantasy Zone II - The Tears of Opa-Opa 
 - Maze Hunter 3D  http://retroachievements.org/Game/10770
 - Power Strike 2 (E)
 - Shinobi
 - Wonder Boy

## Game Gear

 - Fantasy Zone Gear
 - GG Aleste 2 - Power Strike II 
 - GG Shinobi
 - Sonic Drift 2

## Genesis

 - ~~Thunder Force III (`genesis,tf3`)~~  done by Leezer
 - Thunder Force VI (`genesis.tf4j`) | Lightening Force  http://retroachievements.org/Game/293
 - Revenge of Shinobi, The   http://retroachievements.org/Game/94
 - Shadow Dancer - The Secret of Shinobi  http://retroachievements.org/Game/98
 - Shinobi 3: Return of the Ninja Master (`genesis.shinobi3`)  http://retroachievements.org/Game/64
 - Elemental Master (`genesis.elemast`)  http://retroachievements.org/Game/4247
 - Panorama Cotton  http://retroachievements.org/Game/4382
 - Space Harrier II  http://retroachievements.org/Game/81
 - Trouble Shooter  http://retroachievements.org/Game/4726
 - Battle Mania - Dai Gin Jou  http://retroachievements.org/Game/3108
 - Streets of Rage  http://retroachievements.org/Game/55
 - Super Fantasy Zone  http://retroachievements.org/Game/2348
 - Ranger-X  http://retroachievements.org/Game/556
 - Air Buster
 - Arrow Flash 
 - Bio-Hazard Battle (U) | Crying - Asia Seimei Sensou (J)
 - Chiki Chiki Boys (UE)
 - Darius II (J)
 - Dangerous Seed
 - DJ Boy
 - Eliminate Down
 - ESWAT: City Under Siege
 - Fire Shark
 - Gaiares
 - GleyLancer | Advanced Busterhawk Gley Lancer
 - Granada
 - Joe & Mac
 - Hellfire
 - Midnight Resistance
 - OutRun 2019
 - Raiden Densetsu ~ Raiden Trad
  - Rainbow Islands - The Story of Bubble Bobble 2
 - Sol-Deace
 - Steel Empire, The
 - Strider Hiryuu (J)
 - Target Earth (U) | Assault Suits Leynos (J)
 - Truxton
 - Twin Hawk
 - Twin Cobra
 - Whip Rush 2222 AD
 - Wings of Wor | Gynoug
 - Zero Wing (J)

## Sega CD

 - Android Assault: The Revenge of Bari-Arm (U)

## Saturn

 - Darius Gaiden

## Dreamcast

 - Chaos Field
 - Karous

## Playstation

 - CyberSled
 - Valkire no Densetsu - Namco Museum Volume 5

