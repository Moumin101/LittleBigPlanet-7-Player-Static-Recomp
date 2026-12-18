# LittleBigPlanet-7-Player-Static-Recomp
This project is currently WIP: a native Windows (Direct3D 12) static recompilation of **LittleBigPlanet Game of the Year Edition (US, BCUS98208, update 1.30)**, built on [ps3recomp](https://github.com/sp00nznet/ps3recomp).



## AI USAGE (putting this at the very top so if this turns you away I completely understand)

-Yes, this project was developed using AI. If this is something that does not tickle your fancy, you are completely free to not download it and use it. Unfortunately, in today's day and age, more and more people are using AI, and it has gotten to a point that when it comes down to working on projects, having an AI assist you in your work/handle extremely complicated tasks [while ensuring you give it the correct DATA and instructions, not some "hello claude. here are the files for gta6 from xbox. make it run on pc with no mistakes], makes tasks much easier.

-The PlayStation 3 is one of the most complicated pieces of hardware architecture out there, and not using AI would have extended this project to years. I'm no fan of AI either, but considering what I have to do in my field +  my future, I don't really have much of a choice but to learn and truly discover what it's capable of. If you're someone who has managed to excel and continues to excel in this AI era, good for you, and I hope I can somehow reach your height one day.

-Of course, every time a change is made, I make sure to learn what was changed and why (instead of accepting every change blindly).

-The only parts of this project that are completely AI free are the patcher(installer? at this point I haven't fully decided either but it's going to be one or the other).

## What's the purpose of this project?

The entire purpose of this project was to be able to run LittleBigPlanet on Windows, while increasing the maximum playercount from 4 to 7. I introduced LittleBigPlanet to my college friend group, and I always felt bad when one of them would ask to play LittleBigPlanet, I would end up having to decide who gets to play and who has to sit out. Now, that won't be the case, and we can all (hopefully) have fun without feeling left out.

(tldr: I felt bad and wanted to make sure everyone has fun).


## CURRENT GAME REGIONS/VERSIONS SUPPORTED:

-LittleBigPlanet: Game of the Year Edition (BCUS98208)

(adding support for other regions of the game shouldn't' be that hard, but that's a later thing)

## PLEASE PROVIDE YOUR OWN COPY OF THE GAME

- This project contains zero files related to the actual game. The installer (when it's released) provided creates an .exe that patches your game content to be able to run on PC.
- (installer doesn't exist just yet. I'm workin on it, and this will be the only thing made without AI)

## A FEW EXTRA FEATURES

- A few features that were created and added to this game are:
  
  1: Up to 7-Player multiplayer! [Play LittleBigPlanet in a way it wasn't meant to be played!]
  <img width="2157" height="1348" alt="7PresentPlayers" src="https://github.com/user-attachments/assets/92231f33-cd34-4472-8d0d-3daa1ab90b09" />

<img width="352" height="282" alt="image" src="https://github.com/user-attachments/assets/3cab92df-b424-4e6d-a88f-10f2988ac692" />

(yes this means that the score pie also supports up to 7 players)

https://youtu.be/VJN-LZO8U8g?si=tUYnjff8M94Ctn6n

(Gameplay footage from an earlier slightly less stable build)

(All players in the video are controlled with one controller.)


    
  2: Option to increase visual output from 720p ->1440p and Visual 60fps support

  <img width="2469" height="1388" alt="Screenshot 2026-12-12 211734" src="https://github.com/user-attachments/assets/76408525-2016-4840-9a5b-c3e61d40ef2e" />



## CURRENTLY WORKING FUNCTIONS
<img width="766" height="422" alt="image" src="https://github.com/user-attachments/assets/55f57574-b6d8-4202-9a3c-5208b7e77a05" />

Level Importing

<img width="1838" height="1040" alt="Screenshot 2026-12-12 143049" src="https://github.com/user-attachments/assets/cca43ea0-7980-4df3-87e7-744f53c38a35" />
Backing up/Importing your profile (so you can pick up right where you left off on RPCS3 or PS3)


<img width="1909" height="1077" alt="Screenshot 2026-12-12 194521" src="https://github.com/user-attachments/assets/332b2730-b6de-48cd-b4a0-b1bb3bc6a7af" />
Player 1 USB Keyboard chatting (can be enabled by pressing the "/" key (so like Roblox)

<img width="1897" height="1117" alt="Screenshot 2026-12-12 194959" src="https://github.com/user-attachments/assets/23d0dabf-f5a3-421d-b691-817262b626a1" />
(Naming level descriptions/magic mouth dialog)

The ability to connect to a custom server of your choice.

<img width="1918" height="1080" alt="image" src="https://github.com/user-attachments/assets/efc488a1-bcfe-46ef-a38e-b8ba67fc6b7f" />
(Online Multiplayer has not been tested yet)


## CONTROLLER SUPPORT

The following chart below contains the types of controllers that will work on this static recomp.


| CONTROLLER NAME | SUPPORTED | MOTION SUPPORT | BLUETOOTH |
| :--- | :---: | :---: | :---: |
| Playstation 3 Controller (DS3) | Y | Y | Y |
| PlayStation 4 Controller (DS4) | Y | Y | Y |
| Nintendo Switch Pro Controller | Y | Y | Y |
| Nintendo Switch 2 Pro Controller | Y | Y | N (USB ONLY) |
| Xbox Controller | Y | N | Y |


## Is there a release yet?

--not yet, though I'd say that I'm about 85% done w/this.

## STILL IN DEVELOPMENT
--Online support (Currently in: Testing Phase. Almost done, though!) [12/18/2024]

<img width="1748" height="819" alt="image" src="https://github.com/user-attachments/assets/20691ba5-3e02-4917-82a6-c066da487595" />



<img width="1266" height="705" alt="Screenshot 2026-12-18 140031" src="https://github.com/user-attachments/assets/d8cde9cf-b005-46c1-b0c6-f795fc9a4240" />



<img width="1266" height="709" alt="image" src="https://github.com/user-attachments/assets/d41d3af0-5d3e-4420-993e-d2833d6b37d4" />



<img width="1249" height="704" alt="Screenshot 2026-12-18 140758" src="https://github.com/user-attachments/assets/1a1ff56b-194f-46cb-8681-774278f2320b" />




--On-screen text translation (translating all levels with text not in the player's native language to their language)

--From what I've gathered from testing, it's possible to use RPCN to connect to custom servers (which is crazy), and I've been able to successfully connect to a custom server.
--It uses Patchwork's security protection, so if you plan on playing with friends, make sure that they have the correct room password.

## Credits

- [ps3recomp](https://github.com/sp00nznet/ps3recomp) (MIT) -- the recompiler and runtime this builds on.
- LittleBigPlanet is (c) Sony Interactive Entertainment / Media Molecule. FMOD is (c) Firelight Technologies. This project is not affiliated with or endorsed by them.
- Claude for using ps3recomp to translate LitteBigPlanet to PC.
- RPCS3 development team for RPCN being opensource/RPCS3 in general.
- Discord users BAUDELAIRE and COOLGAMER for testing out builds of the recomp (so I can use the performance logs to optimize the game run on as many laptops/PC's as possible)




