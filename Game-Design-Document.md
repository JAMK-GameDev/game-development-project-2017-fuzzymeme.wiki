## Where's My Teddy
### Design Document
Copyright info and credits and whatnot.

## Index
1. [**Overview**](#1-overview)   
1.1 [Theme / Setting / Genre](#11-Theme-/-Setting-/-Genre)   
1.2 [Core Gameplay Mechanics Brief](#12-Core-Gameplay-Mechanics-(brief))   
1.3 [Targeted platforms](#13-Target-platforms)   
1.4 [Project Scope](#14-project-scope)   
1.5 [Influences (Brief)](#15-influences)   
1.6 [The elevator Pitch](#16-the-elevator-pitch)   
1.7 [Project Description](#17-project-description(Detailed))   
2. [*What sets this project apart?*](#2-What-Sets-This-Project-Apart)   
2.1 [Core Gameplay Mechanics (Detailed)](#21-Core-Gameplay-Mechanics(Detailed))   
3. [**Story and Gameplay**](#3-Story-and-Gameplay)   
3.1 [Story (Brief)](#31-Story-(Brief))   
3.2 [Story (Detailed)](#32-Story-(Detailed))   
3.3 [Gameplay (Brief)](#33-Gameplay-(Brief))   
3.4 [Gameplay (Detailed)](#34-Gameplay-(Detailed))   
4. [**Assets Needed**](#4-Assets-needed)   
4.1 [2D](#41-2d)   
4.2 [3D](#42-3d)   
4.3 [Sound](#43-Sound)   
4.4 [Code](#44-Code)   
4.5 [Animation](#45-Animation)   
5. [**Schedule**](#5-Schedule)   


## 1. Overview

### 1.1 Theme / Setting / Genre
- Gory action rogue-like game in a dark magical forest. Where's my teddy plays with the contrast between gore and cuteness.   
### 1.2 Core Gameplay Mechanics (Brief)    
- Moving    
- Aiming    
- Shooting    
- Pick up / drop    
- Swap weapons    
- Pause/unpause    
### 1.3 Targeted platforms
- PC (Steam)   
### 1.4 Project Scope 
- 8 weeks
- Zero budget
- 1620 hours
- Six team members: 
	- Eppu Heilimo
	    - Producer, programming, art
	    - 4500€/month
 
	- Joeli Pikkarainen
	    - Programming
	    - 4500€/month
 
	- Johannes Neubauer
	    - Programming, Level design
	    - 4500€/month
 
	- Juho Nissi
	    - Programming, Audio
	    - 4500€/month
 
	- Matthias Schmidinger
	    - programming
	    - 4500€/month

### 1.5 Influences (Brief)
- Nuclear Throne
        - Rogue-like action game with modern weaponry. Free WASD movement and free aiming with mouse.
- Binding of Isaac
	- Procedural levels using pre-designed areas
- Happy Tree Friends
	- Gore and cuteness.

### 1.6 The elevator Pitch
If it's cute it will kill you!   
   
In a world where an evil magic   
starts turning cute things into evil.   
The beloved teddy-bear of a little girl called   
Ellie is kidnapped. To save her teddy from   
turning into evil, she starts a bloody journey.   
   
Control Ellie through the dark and dangerous world,   
while you fight your way through the cute evil enemies   
and bosses.   
Pick up different kinds of modern   
weapons to help her in the battle. Stay alive,   
since death means game over!   
   
The game is rogue-like action game which surprises   
you with weird contrasts between gore and cuteness.   
Levels are generated proceduraly from   
pre-designed areas to ensure different experience in   
every game.   
   
To sum it:   
   
Guns, gore and extreme cuteness!   

### 1.8 Project Description

The project has only eight weeks to be finished and there are six members in the development team. The project emphasizes on good mechanics, because five out of six members of the team are programmers. The project will be done in Unity3D, to save time. The game uses 3D graphics to illustrate the contrast between gore and cuteness. To save time, free assets might be used. 

Aim of the project is to learn Unity3D while doing something new. Reflecting on the team composition the game will use procedural level generation and low polygon models. Decision making in the project is democratic while the producer has the last word. To accomplish the project, the team will use some agile methodologies loosely, like scrum and kanban.

## 2. What sets this game apart?
- The theme which contrasts gore and cuteness. 

### 2.1 Core Gameplay Mechanics (Detailed)

- Moving    
     - Move around the field by using the arrow keys or (W,A,S,D)
	- (W) key is for moving up on the playground
	- (A) moves the character to the left
	- (D) moves the character to the right
	- (S) moves the character down
	- Arrow Keys work the same as (W,A,S,D)

- Aiming    
     - This will be done by pointing with the mouse 
       - The aiming just gives the direction to shoot, not a specific point on the map
       - Aiming by mouse does NOT change the direction the character if moving (if it is at that moment)

- Shooting    
     - Left-click on your mouse (M1)
       - Left-click just fires the bullets right in the direction you are currently aiming (also possible with melee 
          weapons for example swords or sticks)
       - If you remain on the mouse button (M1), the weapon will fire again and again until you release the key or you do 
         not have any ammunition left on your weapon

- Pick up / drop    
     - You can pick up weapons or other items by standing on it and pressing the (E) key
       - If you have free slots, the picked up weapon will put in one of them
       - If not, you will drop your current weapon
       - Drop a weapon by picking up antoher one while equipped or pressing the (F) key
       - Pressing the (F) key drops the weapon and frees the slot 

- Swap weapons    
       - (1,2,3,4) Keys to switch between your weapon-slots
         - Slot 4 is a melee weapon, which you can not drop
         - Slot 1 to 3 represent weapons you can pick up and use during your adventure

- Pause/unpause    
       - (SPACE) key to freeze the game or to continue it    
    
- Open/close menu    
       - (ESC) Key to pause and enter the menu    

## 3. Story and Gameplay

### 3.1 Story

The story revolves around a little girl called Ellie. She lives in a happy small town near a forest.   
Her daily life is shattered when a dark magical force starts rising in the forest. The source of the magical force is a sad, ugly and broken hearted teddy-bear Azazel. To get revenge for being called ugly, he starts to turn cute things into evil followers. 

Ellie's beloved teddy-bear Lucas gets kidnapped by Azazel, because Lucas is the cutest and most loved teddy-bear in the world. To save Lucas before he gets turned, Ellie starts a bloody journey into dark deep forest. Azazel commands his evil followers to stop Ellie, while he tries to gather the power to turn Lucas into evil.

Ellie reaches the deepest corner of the forest, the final battle begins. After achieving victory Ellie walks out of the forest while smiling at the bloody corpses of the former cute things. 

### 3.4 Gameplay 

The player controls Ellie with WASD keys and aims with the mouse. To progress in the game the player moves from room to room while fighting enemies. The enemies are passive until provoked or approached, when on offensive they start shooting and moving towards the player. Upon taking damage the player loses "health" and when it reaches zero, the game ends. When the player kills an enemy, there's a chance of an item dropping. 

There are several items in the game. Different kinds of modern weapons, like pistols, rifles and shotguns. Enemies can also drop health. Enemy statistics, like health and power depends on random chance, progression and the weapon type. The player has three slot inventory, which can be filled with different weapons. There's also a fourth slot which is reserved for a melee weapons (stick). If the player picks up a weapon while the inventory is full, the equipped weapon is swapped. 

Levels are proceduraly combined from pre-designed areas to make the gameplay unique every time. When player enters an area, the pathways are locked until he clears the area from enemies. After clearing the enemies player can choose a path, if the area has several pathways. When the player reaches the last room, they are challenged by a boss. The bosses have different AI from the normal enemies. The bosses also have unique fighting abilities like different magical skills.

## 4. Assets

### 4.1 2D   
- Textures   
    - Environment   
	- Grass   
        - Transparent   
        - Dirt      
        - Rocky ground   

    - Model Textures   
        - Girl   
        - Boss   
        - Rabbit   
        - Teddy-bear        

    - Simple weapon textures   
        - Pistol   
        - Rifle   
        - Shotgun   
        - Stick      

    - Other   
        - Blood splash        

### 4.2 3D   
- Characters List   
        - Girl   
        - Teddy   
        - Boss (Big teddy)   
        - Bunny   
   
- Environmental Art Lists   
	- Rocks   
	- Trees   
	- Tree stumps   
	- Bushes   
        - Grass   
        - Tree trunks   

- Weapons   
        - Pistol   
        - Rifle   
        - Shotgun   
        - Stick    

   
### 4.3 Sound
- Music    
        - Main music   

- Sound List (Player)   
	- Moving (steps)   
        - Shoot   
        - Getting hit   
        - Blood splash   
        - Death sound   
        - Reload sound   
        - One liners   

### 4.4 Code   
- Character Scripts      
        - PlayerMovement   
        - CameraMovement      
        - WeaponSystem   
        - Inventory   
        - Stats   
        - PlayerAnimation   

- Ambient Scripts (Runs in the background)   
        - Level Generation   
        - Entrances   
        - Music   
        - EnvironmentAnimations   
        - Level (Area based operations)   
        - Game manager   
        - Minimap   
        - Enemy Spawner   

- NPC Scripts   
	- ItemDropping   
        - WeaponSystem   
        - Stats   
        - TeddyAI   
        - BunnyAI      
        - BaseAI   
        - Spawning   
- Boss   
        - BossAI   
        - ItemDropping   
        - WeaponSystem   
        - Stats   
   
- Shaders   
        - Minimap shader   
        - FogOfWar shader   

### 4.5 Animation
- Environment Animations    
	- Pathway entrances   

- Character Animations 
	- Run (Forward, Backward, Left, Right)   
        - Hold weapon, upper body (One handed, Two handed, Melee)   
        - Idle   
        - Shoot   
        - Melee   
   
- NPC   
     - Teddy   
	- Run   
        - Idle   
        - Hold weapon   
     - Bunny   
	- Run   
        - Idle   
        - Hold weapon   
        - Transform (stands up)   
     - Boss
        - 

## 5. Schedule   
   
