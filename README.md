# LittleBigPlanet 7-Player Static Recomp
This project is currently WIP: a native Windows (Direct3D 12) static recompilation of **LittleBigPlanet Game of the Year Edition (US, BCUS98208, update 1.30)**, built on [ps3recomp](https://github.com/sp00nznet/ps3recomp).



## AI USAGE (putting this at the very top so if this turns you away I completely understand)

-Yes, this project was assisted with AI. If this is something that does not tickle your fancy, you are completely free to not download it and use it. Unfortunately, in today's day and age, more and more people are using AI, and it has gotten to a point that when it comes down to working on projects, having an AI assist you in your work/handle extremely complicated tasks [while ensuring you give it the correct DATA and instructions, not some "hello claude. here are the files for gta6 from xbox. make it run on pc with no mistakes], makes tasks much easier.

-The PlayStation 3 is one of the most complicated pieces of hardware architecture out there, and not using AI would have extended this project to years. I'm no fan of AI either, but considering what I have to do in my field +  my future, I don't really have much of a choice but to learn and truly discover what it's capable of. If you're someone who has managed to excel and continues to excel in this AI age, good for you, and I hope I can somehow reach your height one day.

-Of course, every time a change is made, I make sure to document what exactly was changed and why (So I can have a better understanding of what is going on, and not just accepting everything blindly) 

-The only parts of this project that are completely AI free are the patcher(installer? at this point I haven't fully decided either but it's going to be one or the other), and the in-game optional features

## What's the purpose of this project?

The entire purpose of this project was to be able to run LittleBigPlanet on Windows, while increasing the maximum playercount from 4 to 7. I introduced LittleBigPlanet to my college friend group, and I always felt bad when one of them would ask to play LittleBigPlanet, I would end up having to decide who gets to play and who has to sit out. Now, that won't be the case, and we can all (hopefully) have fun without feeling left out.

(tldr: I felt bad and wanted to make sure everyone has fun).

## PLEASE PROVIDE YOUR OWN COPY OF THE GAME

- This project contains zero files related to the actual game. The installer provided creates an .exe that patches your game content to be able to run on PC.

## A FEW EXTRA FEATURES

- A few features that were created and added to this game are:

  1: Option to increase visual output from 720p ->1440p (as long as your device is strong enough)

  2: Visual 60fps (The game will visually look like its running at 60fps, but will still internally run at 30fps)



## What is here

- Right now this repository is a fork of [ps3recomp](https://github.com/sp00nznet/ps3recomp) and holds only ps3recomp's own code (its original README is in `README-ps3recomp.md`). The LittleBigPlanet files (patch scripts, build scripts, launchers and the investigation notes) will be added here when the project is ready for release.

## What might be coming next?

-At some point, I do plan on implementing Online Support. I don't really have any idea how server connections work (since that's not really what I'm studying in college), so learning how that works and implementing it will be a worthwhile task (so for now you'll have to download levels from a level archive and run them here)

## Credits

- [ps3recomp](https://github.com/sp00nznet/ps3recomp) (MIT) -- the recompiler and runtime this builds on.
- LittleBigPlanet is (c) Sony Interactive Entertainment / Media Molecule. FMOD is (c) Firelight Technologies. This project is not affiliated with or endorsed by them.
- Claude for figuring out PS3 system architecture and how to apply it to PC, because this would have taken me years without it.
- 


