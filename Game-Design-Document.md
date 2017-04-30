# Working Title <a name=""></a>
Reptile Rampage/(The) Dino Dilemma

# Table of contents
1. [Team](#Team)
2. [Concept](#concept)
3. [Theme](#theme)
4. [Game Overview](#gameoverview)
5. [Fun](#fun)
6. [Unique](#unique)
7. [Goals](#goals)
8. [Non Goals](#nongoals)
9. [Feature List](#featurelist)
10. [Sample Users](#sampleusers)
11. [Demographic](#demographic)
12. [Characters](#characters)
13. [Story](#story)
14. [Aesthetic](#aesthetic)
15. [Risks](#risks)
16. [Planning](#planning)
17. [Control Scheme](#controlscheme)
18. [Game Mechanics](#gamemechanics)
19. [Tech Overview](#techoverview)
20. [Content Overview](#contentoverview)
21. [Concept Drawings](#pictures)

# Team <a name="Team"></a>
Blue Team

### Team Members <a name=""></a>
Joe Gasparich  
Percy Hu  
Rory O’Connor  

### Roles <a name=""></a>
<strong>Joe</strong> – Design // Art // Programming  
<strong>Percy</strong> – Design // Level Design // Programming  
<strong>Rory</strong> – Design // Writing // Programming  

# Concept <a name="concept"></a>
A rip in space time has dumped a deluge of dinosaurs on Doom Island and Gavin the mad scientist has turned them into Triassic Turret Tripods by fitting them with huge guns, in this twin stick shoot em up, slay hordes of weaponized dinos and stop the madman Gavin before he takes over the world!

# Theme <a name="theme"></a>
Reptile Rampage/(The) Dino Dilemma is an Island/Military/Sci-fi action shooting game inspired by titles like Nuclear Throne and Hotline Miami.

# Game Overview <a name="gameoverview"></a>
The game takes place on an island populated with aggressive armed dinosaurs that attack the player from melee or range depending on the enemy type. It has 3 themed levels, a level boss for each including the final boss Gavin, the games antagonist. The game involves navigating terrain, killing enemies and avoiding death.

# Fun <a name="fun"></a>
A key area we are focusing on for the development of this game is player feedback. The game will include screen shake, score popups, blood splatters and flashing shots and other elements to make the game exciting to play and giving the player plenty of positive feedback for doing well in the game. We are also focused on creating tight, well tuned controls that feel easy to play with to make the game more enjoyable fun.

# Unique <a name="unique"></a>
The dinosaurs have guns, haven't seen that around much.

# Goals <a name="goals"></a>
* Tight, satisfying controls
* Extensive player feedback
* 15-20 minute campaign with replay value

# Non-Goals <a name="nongoals"></a>
* No grind
* No excessive complexity

# Feature List <a name="featurelist"></a>
* Twin Stick Controls
* 3 Levels
* 3 Bosses
* 10+ Unique Weapons
* Destructible objects
* High Scores
* Controller Support
* Satisfying Gameplay

# Sample Users <a name="sampleusers"></a>
* Peers from other teams
* Friends (both gamers and non-gamers)

# Demographic <a name="demographic"></a>
People with some free time looking for 15 minutes of simple, engaging, gameplay.

# Characters <a name="characters"></a>
* Chad Thundergun, a ramboesque action hero out to save the world
* Gavin the mad scientist, who conducts evil studies in his secret lab

# Story <a name="story"></a>
A rip in space time has dumped a deluge of dinosaurs on Doom Island and Gavin the mad scientist has turned them into Triassic Turret Tripods by fitting them with huge guns. You are Chad Thundergun and its your job to slay these cold blooded killers and stop the mysterious experiments going on inside Gavin's evil lab hidden high in the mountains. Foil Gavin's evil plot and save the world before its too late!

# Aesthetic <a name="aesthetic"></a>
In terms of art direction, we decided to go with an arcade theme. The player will see an arcade cabinet around the game, and we will have various arcade-y elements such as “Insert coin to play” and potentially buttons and a joystick visible below the screen that move with the players input.
Due to the arcade theme, as well as a lack of ability to do any other style, we decided to go with a pixel art aesthetic. This will help the game look reminiscent of retro games and could give a sense of nostalgia to older players who played games back in the 80s/90s.
We want the game to look very "flashy" with lots of bright explosions, projectiles and score numbers as well as lots of particles such as blood, dust, smoke.

# Risks <a name="risks"></a>
* Controls are not fluid  
* Heavy asset demands
* Hard to balance fun (a balance between making it too easy and making it a fun rampage)
* AI and path finding posing a technical challenge
* Creating engaging boss scripting

# Planning <a name="planning"></a>
* <strong>Question</strong>: How to make a simple shooter game feel satisfying?
* <strong>Question</strong>: How to make an enemy AI feel fair and challenging?

<strong>Prototype Stage:</strong>

* Percy:  Level design for the first level --->player controls--->wall collision--->player shooting--->camera shake--->camera follow--->switch weapon--->simple damage system
* Joe: Generate more game and concept art and assist with the creation of the AI prototype
* Rory: AI testing prototype with movement ---> collision ---> pathfinding ---> basic enemy AI

### Schedule <a name=""></a>
* Week 1: Finish 70% of the features.
* Week 2: Finish the rest 30% and if there's time left, implement the stretch features.
* Week 3: Polish the game.

# Control Scheme <a name="controlscheme"></a>
### Keyboard <a name=""></a>
* WASD = Movement
* Mouse = Aim
* Mouse Left Button = Fire Primary Weapon
* Mouse Right Button = Fire Secondary Weapon  
* Escape = Pause

### Gamepad <a name=""></a>
* Left Stick = Movement
* Right Stick = Aim
* Right Trigger = Fire Primary Weapon
* Left Trigger = Fire Secondary Weapon
* Start = Pause

# Game Mechanics <a name="gamemechanics"></a>
### Game Logic <a name=""></a>
The character moves around levels in 8 directions, encountering regular in level enemies and a boss enemy at the end of each level. The player dies when health reaches 0 and is returned to the start of the current level. Improved weapons can be found in crates. The player wins if he can progress through the levels and defeat the final boss.  

### Balance <a name=""></a>
The game will not be especially difficult, with balance favoring the player, so he can kill large amount of enemies which is very satisfactory. Difficulty will increase as the game goes on through more total enemies who do more damage and fire more bullets. 

### Control Scheme <a name=""></a>
The player is controlled in a twin stick style, WASD keys control movement and the mouse controls look direction and aiming.

# Tech Overview <a name="techoverview"></a>
### AI <a name=""></a>
Enemy units will spawn in certain areas and start patrolling within a given range, once the player is seen by enemy units, the enemy will start chasing or firing projectiles at the player.

### Path finding <a name=""></a>
We will be using a modified version of the A* algorithm to ensure the path finding scripts work smoothly with our game. 

### Strategy <a name=""></a>
Players need to kill enemies to progress further into the game and gain points which can be used to compare with other players. Players can find hidden crates inside each level which contains better gear and are usually found near elite enemies. Players can also use explosive barrels to kill enemies by shooting them to make them explode but must also avoid them in case enemy shots trigger them. To progress into the next level, players need to kill the current level boss.

### Loading / saving (levels, game state etc) <a name=""></a>
The game will have a save point after each level boss.

# Content Overview <a name="contentoverview"></a>
### Levels <a name=""></a>
* <strong>Beach  </strong>  
Level 1: You are dropped on the beach on the edge of the island with nothing but a basic pistol, against the lowest difficulty enemies you should fight your way through and collect some better equipment. The level boss is the Triceratops (see below).
* <strong>Jungle  </strong>  
Level 2: You have progressed deeper into the island and now face thick undergrowth and an increased number of more dangerous enemies. Mid to high level gear can be found here. The level boss is the T-Rex (see below).
* <strong>Lab  </strong>  
Level 3: You find Gavin's Lab high in the mountains, navigating its eerie corridors and facing Gavin in a mechanized dodo suit as the final boss.

### Characters<a name=""></a>
* <strong>Player</strong>  
You are Chad Thundergun, dropped on the island by the *spy agency* to take out Gavin, armed with your totally cool one-liners you have to be the baddest dude ever and save the world.  
* <strong>Dr. Gavin</strong>  
The Mad Scientist antagonist who has created weaponized dinosaurs to defend his evil secret lab on Doom Island, who knows what else he is getting up to in there.   

### Enemies <a name=""></a>
<strong>Regular Enemies: </strong>
* <strong>Velociraptor</strong>  
Basic enemy, it can't shoot it only runs towards the player for melee attacks, always spawn in packs.
* <strong>Stegosaurus</strong>
A ranged attacker, it fires shots from its horns as well as having a stomp attack that fires a ring of shots.
* <strong>Ankylosaurus</strong>  
A ranged tank, it swings its tail to fire a spread of shots and also has a close ranged melee swipe attack.


<strong>Level Bosses:</strong>
* <strong>Triceratops</strong>  
The Triceratops is the boss that appears at the end of the Beach Level, Gavin has replaced his horns with guns. Attacks include firing firing from his head, and a ground stomp that sends a hail of bullets in all direction.
* <strong>T-Rex</strong>  
The T-Rex is the most fearsome of the dinosaurs, even more so after being fitted with twin rocket launchers. He attacks by shooting the launchers at the player or he lets out a mighty roar, launching a volley of shots.


<strong>Final Boss:</strong>
* <strong>Gavin: Final Form</strong>  
Gavin is manning his giant mecha-dodo, posing the games greatest challenge, spewing a huge amount of shots all over the screen.

### Items  <a name=""></a>
* <strong>Crates</strong>  
Search crates for improved weaponry or treasure
* <strong>Treasure</strong>  
Treasure collected from crates and slain enemies increases your high score
* <strong>Destructible Rocks</strong>  
Obstacle rocks that can be broken by the rocket launcher
* <strong>Exploding Barrels</strong>  
Its in the name, can be triggered by player or enemy shots

Guns:  
* Pistol  
* Machine Gun
* Dual-Wield Uzi
* Chain Gun  
* Shotgun  
* Rocket Launcher  

### Sound / Music <a name=""></a>
Most music is being outsourced to a trusted collaborator, with some extra music being used from old projects, this will include at least:  
* Level Music  
* Boss Music  
  
Sound Effects for guns, enemies, characters etc. will be taken from internet sources.

### GUI <a name=""></a>
The GUI will include information in a player HUD and menus for selection and settings, these are some mockups:
![Start Menu](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/GUI-Mockups/start.png)
![Pause Menu](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/GUI-Mockups/pause.png)
![HUD](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/GUI-Mockups/hud.png)
![Game Over](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/GUI-Mockups/gameover.png)

# Concept Drawings<a name="pictures"></a>
![1. Characters](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/Concept%20Drawings/Scan.jpg)
![2. First Level](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/Concept%20Drawings/Scan1.jpg)
![3. Weapons](https://github.com/roconnorr/reptilerampage/blob/master/Documentation/Images/Concept%20Drawings/Scan2.jpg)


