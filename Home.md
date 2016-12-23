# FINAL PROJECTS FROM STUDENTS:

- "Robert in Space" http://sites.bxmc.poly.edu/~hyuntaechoi/GameDev/Robert_In_Space/
- "Chicken Fight" http://sites.bxmc.poly.edu/~kevinzeng/ChickenFight/
- "Bumper Birds" http://sites.bxmc.poly.edu/~tiffanylieu/AFS/index.php/2016/12/21/bumper-birds/
- "Bakery Bash" http://sites.bxmc.poly.edu/~calvincheang/BakeryBash/


***
archived info:
***

# FINAL PROJECT, deliverable due on 12/21 (one week after last day of class)
- **DEPARTMENT REQUIREMENT, 5% OF YOUR GRADE:** files must be publicly hosted on an BMXC NYU Poly IDM server (talk to Elton Kwok, MAGNET 883, eltonkwok(at)nyu.edu, for space on sites.bxmc.poly.edu) 
- 1 publicly accessible webpage with 1+ screenshots and 1 paragraph description, and playable build of your game (either an embedded WebGL build, or download links to both the Windows AND OSX Standalone builds in .ZIP files)... the webpage does not have to look nice, it just has to document everything
- 300 word "post-mortem" write-up that you write together as a group, submit it via Slack message (or @ me in Slack)... discuss: (1) the original plan and concept, division of responsibilities and the general work that each person did (2) what "went right", (3) what "went wrong", technical challenges and Unity problems, workflow issues, (4) what else you would do if you had more time, (5) anything else you think I should know

***

# WEEK 13 HOMEWORK

## PLAYTEST ANOTHER ITERATION ON MONDAY 12/5
- what was the feedback from last playtest session?
- what needs to be done next?
- who should do what?
- do you need any help to do ____?

### SUGGESTED FEATURES TO ADD:
- music? (remember how much of a difference it made in the Juice It Or Lose It video talk???)
- player sounds, sounds for impacts, sounds when you pick up a powerup, etc. basically every important in-game event should have its own sound
- screen shake upon certain impacts/events (when a player gets hurt, etc.)
- change player graphic (flash red? flash white? grow larger?) briefly when a player gets hit
- add a start screen that says (a) the title of your game, (b) the controls, (c) the goal of the game... **HINT: make the start title screen in a separate scene, and then load your "game scene" afterwards!**
- add end screen(s) (can be a separate scene or not, up to you)
- do level design? have more than 1 level if you want? you can load a random scene each time you progress from the title screen, or make your own level select scene ("press 1 to go to the Dungeon level, press 2 to go to Mom's Basement level")

### SOUND RESOURCES
- sound synthesis: in class we used BFXR http://www.bfxr.net/
- sound recording: most popular free lightweight audio tool is Audacity http://www.audacityteam.org/
- sound downloads: http://www.freesound.org/ is the biggest free sound database, pretty high quality, you'll probably want to trim/mix the sounds in Audacity
- free music: games usually use https://incompetech.com/ for free music

***
***

# WEEK 12, due Nov 28
- have another iteration ready to test on Monday
- have a first pass on graphics (skin the player objects at least)
- make sure you have win/loss states implemented and coded
- respond to the feedback you got
- meet at some point in real-life for 1-2+ hours

***
***

# WEEK 11 HOMEWORK, due Nov 21
## have a Unity prototype ready to playtest
- don't do any final graphics or sounds, just have an "unskinned" basic game that's like "orange sphere vs. blue sphere"
- how to share and merge work? use Assets > Import / Export Package

## journal 11, read Game Feel ch. 1, write a short response: https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-11:-Game-Feel,-ch.-1

***

# WEEK 10 HOMEWORK, due Nov 14

### FINAL PROJECT: INITIAL PROTOTYPES
- examples of paper prototypes: https://www.youtube.com/watch?v=8lUYlo08qtI or https://www.youtube.com/watch?v=k-nfWQLmlMk (those examples use gamepad / tablet touch... yours should use keyboard / mouse!)
- come up with 2-3 different ideas, and paper prototype each idea... don't bother with menu screens, focus on main game
- next week, you will "test" your "video games" with classmates... and then as a group, you'll commit to one idea and start developing it in Unity
- DO NOT OPEN UNITY YET!!! KEEP IT SIMPLE!!! YOUR PAPER PLAYTEST SHOULD LAST 2-5 MINUTES
- basic questions your paper prototype should answer: cooperative or competitive? player controls? camera perspective? goal of game? intended experience goal? typical strategy?

***

# FINAL PROJECT (deliverable due Dec 19)
- make a 2 local multiplayer game for ages 10+ ("local multiplayer" = both players on same machine)
- go for "simple, but interesting"
- must use mouse / keyboard
- competitive or cooperative?
- banned: no comics, anime, fantasy, sci-fi, military, no zombies, no licensed IP or fan games

## FINAL PROJECT GROUPS
- Orlando, Tiffany, Laila, Adrienne
- Quan, Matthew, Harvey, Saif
- Calvin, David, Fannie, Kimberly
- John, Kevin, Dinesh

***
***

# WEEK 9 HOMEWORK, due Monday Nov 7

## reminder: no class on Wednesday Nov 2 (Robert is away in Vancouver delivering a talk)

## journal 08: Crayon Physics and ch. 8 GDW https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-08:-Crayon-Physics---ch.-8-GDW

## build a Rube Goldberg machine in Unity with 2D physics
- create 7+ phases (20 dominoes = 1 stage), like 1-3 minutes long
- no default Unity colors
- add school appropriate music (Ok GO music is banned)
- 2 options for camera: a static camera that's zoomed out all the way, OR a physics-based camera (parent the camera to a physics object)
- if you need inspiration, youtube "rube goldberg machine"... but avoid ropes / cloths / deforming things, that's hard to do

### to turn it in, let's practice exporting
- build out a Windows standalone executable and (a) ZIP up your game, (b) put it on the class Slack https://fall2016intro.slack.com/ 
- include BOTH THE EXE AND THE _DATA FOLDER!!!
- to ZIP in Windows, select EXE and _DATA folder > right-click Send To > Compressed Folder
- to ZIP in Mac OSX, select EXE and _DATA folder > right-click Compress Items

***
***

# WEEK 8 HOMEWORK, due Monday 10/31
- complete both sides of the code worksheet ("Classes", "if statements"), it's OK if you get wrong answers, you will get full credit as long as you completed it
- complete the Text Adventure lab (including the last step: PERSONALIZE IT AND MAKE IT YOUR OWN! rewrite all the text, change the default colors, add a custom font from dafont.com, add 2 more rooms and 1 more gate... keep the game small and simple, it should take like 2-4 minutes to complete)... BE READY FOR TO SHOW / PLAYTEST IT IN-CLASS NEXT WEEK
- complete JOURNAL 07: https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-07:-10PRINT-ch.-10-25,-and-Rat-Chaos


***
***

# WEEK 7 HOMEWORK, due Monday 10/24
- BRING YOUR LAPTOP ON MONDAY! begin bringing your laptop to class from now on
- on your laptop, have Unity 5.4 or later ALREADY downloaded and installed and activated (free version is OK)
- turn-in your midterm deliverable on Monday

## MIDTERM DELIVERABLE, due Monday 10/24
- unfortunately we will not have time to playtest on Monday, you'll just turn this in at the beginning of class

### finalized board (hand-drawn or printed) and all needed game materials

### finalized printed ruleset with:

1. game title
2. names of game designers
3. number of players, recommended ages
4. materials
5. general goal of the game
6. setup
7. how to play / how to take a turn
8. special cases or events
9. how to end the game
10. analyze in terms of Huizinga's types; what would a normal player do, what would a cheater do, what would a spoil-sport do?
11. analyze in terms of Bartle's types; what would an Achiever do? an Explorer? a Socializer? a Killer?
12. development story (100+ words); what was the initial game design? how did that change over time? what was the feedback you got on each iteration?

# WEEK 5 + 6

### due to really really bad timing, there's no class on Oct 5th, 10th, or 12th
- see you on October 17

### JOURNAL: read Rooie Rules + cheat at a non-digital game, write about it https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-05:-Rooie-Rules---cheating-experiment
- up to you, whether to cheat a little or cheat a lot / whether to confess at the end
- "try to cheat" for real, what does cheating require of us?... but if you really can't bring yourself to cheat at all, then it's ok, you're a good person

### design another iteration of your game to test... due date is now pushed to October 24th

### during october 10-14, run a playtest with people OUTSIDE of this class
- document the playtest with photos or video, post them in the Slack
- if you want an easy playtest, go to playtest Thursdays 5-7 pm on MAGNET, lots of people there to test your game AND free pizza

***
***

# WEEK 4

## no class next Wednesday, Oct 5 (Robert has to give a talk at a conference at CMU)

## reading + journal: Game Design Workshop ch. 3 https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-04:-GDW-ch.-3,-due-Oct-3

## meet as a group to create your FIRST CRAPPY PROTOTYPE... we will playtest on Monday!
- join the class Slack to collaborate better with your group https://fall2016intro.slack.com/
- but meet for 2-3 hours in REAL-LIFE to make your prototype
- do NOT make it look nice, just make it functional and make it work!

### midterm project: make a track board game (a game where players move pieces around on a board) for ages 6-99
- 3-4 players
- NOT too simple, NOT too complicated
- BANNED THEMES / TOPICS: military, zombies, fantasy (dragons, orcs, etc.), sci-fi (spaceships, star wars), anime, comic books, any licensed property... this is all well-trod territory in games already, we don't need anymore
- DO NOT use dice for 1:1 player movement (e.g. 1 = move 1 space, 2 = move 2 spaces... notice almost every game used cards or special dice!)

***
***

# WEEK 3

### meet as a group to finish your lab assignment... just do your best to match the theme
- I highly recommend meeting IN REAL-LIFE for 1-2 hours to get this done... meeting solely over google docs or skype will make your meeting drag on for a very long time

### design: finish designing and writing a *COMPLETE* ruleset with your group
- name of game, name of developers
- what AESTHETIC were you assigned?
- how many PLAYERS? (3-4) how are they organized? (2v2?)
- what MATERIALS do we need to play?
- how do we SETUP the game?
- what is the general GOAL of the game?
- HOW TO PLAY? what does a player do on their turn?
- what are the possible OUTCOMES for the game to end?
- analyze: what DYNAMICs are in your game? (see MDA reading)

### be ready to playtest next Monday

### read and journal: the MDA framework https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-03:-MDA,-due-Sep-26

***
***


# WEEK 2

### design: finish writing the *COMPLETE* modded Checkers ruleset with your partner
- COMPLETE rules! pretend the reader / player has never played checkers before, ever
- ORGANIZE YOUR RULES INTO SECTIONS! (Setup, How to Play, How to Win)
- BRING A WRITTEN HARD COPY OR PRINT-OUT TO CLASS ON MONDAY
- hint: meeting in-person goes MUCH FASTER than e-mail or google docs

### play: Way To Go lessons #1-12 http://playgo.to/iwtg/en/, then try to beat a Level 0 AI on a 9x9 board http://www.cosumi.net/en/

### read + journal: chapter 2 of Game Design Workshop https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-02:-GDW-ch.-2---Way-To-Go-(due-Sep-19)

***
***

# WEEK 1

### design: a personal Turtle Wushu variant for ~7-8 players... write out the COMPLETE rules on paper (!) so we can playtest them next week

### read: chapter 1 of Game Design Workshop by Tracy Fullerton (2nd edition... but 3rd edition is probably similar?)

### journal: week 1 https://github.com/radiatoryang/fall2016_introtogamedev/wiki/Journal-01:-Game-Design-Workshop-ch.-1,-due-9-12

### play: ANY NON-DIGITAL GAME for at least 15 minutes, write about it in the journal link above