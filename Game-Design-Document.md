# Game Design Document (GDD)
##Game Name Here
###Design Document
Copyright info and credits and whatnot.

### Index
1. [**Overview**](#1-overview)   
1.1 [Theme / Setting / Genre](#11-)   
1.2 [Core Gameplay Mechanics Brief](#12-)   
1.3 [Targeted platforms](#13-)   
1.4 [Monetization model (Brief/Document)](#14-)   
1.5 [Project Scope](#15-)   
1.6 [Influences (Brief)](#16-)   
1.7 [The elevator Pitch](#17-)   
1.8 [Project Description (Brief)](#18-)   
1.9 [Project Description (Detailed)](#19-)   
2. [*What sets this project apart?*](#2-)   
2.1 [Core Gameplay Mechanics (Detailed)](#21-)   
3. [*Story and Gameplay*](#3-)   
3.1 [Story (Brief)](#31-)   
3.2 [Story (Detailed)](#32-)   
3.3 [Gameplay (Brief)](#33-)   
3.4 [Gameplay (Detailed)](#34-)   
4. [*Assets Needed*](#4-)   
4.1 [2D](#41-)   
4.2 [3D](#42-)   
4.3 [Sound](#43-)   
4.4 [Code](#44-)   
4.5 [Animation](#45-)   
5. [*Schedule*](#5-)   


Game Overview
Summary
Gameplay
Mindset
Highlights
System Design
Input
Output
Behaviors
Requirements
Unique Systems
Other Systems
World Design
Setting
Subsettings
Level Designs
Visual Design
Color Palette
Stylistic Attributes / Elements
Effects
Music/Sound Design
Sound Palette / Instrumentation
Stylistic Attributes / Elements
Effects
Required Assets
Schedule
Other Notes

Game Overview
Summary
Brief summary of the game. A kind of elevator pitch. Keep it simple.
Gameplay
What role will the player take on? What is their *goal*, what *obstacles* stand in their way, and what are the *tactics* they'll use to overcome them?
Mindset
How will the player feel throughout the game? What is their initial *expectation*? Should they feel powerful enough to overcome all the *obstacles* right out of the gate? Or should they feel overwhelmed at the challenge, in search of the proper *tactics*?

What is the pace of the game? Is it a race against time, or does it require careful and deliberate planning/exploration?

Highlights
What makes this game stand out?
Are there any new mechanics?
New uses of old mechanics?
Interesting aesthetics?
Twists?
Interesting algorithms?
System Design
Input
How will the player interact with the game? Keyboard, mouse, joystick?
What kind of actions will the player be able to perform?
Walking, running, shooting, jumping, attacks, combo moves, etc?
If there are too many, how can you make them easy to use?
Output
What kind of reactions will the system generate?
What happens when a player collides with another entity?
Will platforms fall when walked on? Will enemies get knocked back on attack?
Will enemies need to respond to the actions of other enemies?

Behaviors
Player
Can directly listen for input
Can spawn variety of projectiles
Enemies
Can spawn variety of projectiles
Can follow paths
Can be knocked back (by projectile)
Can be stunned (by projectile)
Uses state machines
Switches/buttons
Can be toggled
Can interact with platforms
Can spawn projectiles and enemies
Platforms
Can follow paths
Can be switched on and off
Props
Can be interacted with (rigid body)


Requirements
Unique Systems
Are there any unique systems/algorithms you’re going to have to implement? Describe them, and the process you’re planning to use to implement them.

Some examples might be Portal’s portal system, Spelunky’s level generation, or Spore’s character designer
Other Systems
Scene graph
Application state management
Nav meshes
Bezier paths
A* path finding
FSMs, decision trees
Observer pattern (event listening)


World Design
Setting
Time and place, if applicable. Medieval dungeon, perhaps?
Subsettings
Cell block
Torture chamber
Crypt
Hell



Level Designs
Cell block
Goals
Escape
Obstacles
Cell door, guards
Tactics
Murder guard, steal key
Expectation
Might not succeed, but death comes either way
Learned Mechanics
Explicitly taught
Call for attention / distract.
Attack
Implicitly learned
Enemies follow sounds
Attacks can be blocked
Dead enemies drop loot

… Add as many copies of the previous section as you need… Ctrl+Enter for a page break
Visual Design
Color Palette
What kind of color scheme are you planning to use?
Dull, desaturated colors?
Lively, vibrant colors?

How will they be applied to the game objects? Will they be silhouettes? Will they be outlined? Will they be shaded? How so?

Is there an existing work or two you want to draw from? Reference material is key.

Stylistic Attributes / Elements
Any particular visual motifs (signature shapes/effects) you're planning to incorporate into the overall style?

Cute, round shapes? Aggressive, harsh triangles? Obscured silhouettes?

What about design languages? Should enemies or hazards be of a certain color or shape?

What about to call attention to specific parts of the game?
Nostalgic film noir, tense wide angle cameras, glitchy static?

Any visual influences (cultural, setting)?
Mayan, celtic, post-apocalyptic dystopia, alien, etc.?
Effects
What kind of visual effects are you going to need for this game?
Motion blur? Bloom? Film noir?

Music / Sound Design
Sound Palette / Instrumentation
What are you going for with the instrumentation?
Dark, bassy tones? Happy, high-pitched tones?

Even electronically synthesized instruments can use a well-grounded basis. What real instruments do you want to base your palette on?
Where is the emphasis, which instruments (if any) will carry the focus?

Is there an existing song or two you want to draw from? Reference material is key.
Stylistic Attributes / Elements
Any particular musical/auditory motifs (signature phrases/effects) you're planning to incorporate?

Does the game have a specific 'theme' you want to reuse throughout the soundtrack?

Will you use musical cues to draw attention to certain parts of the game?
Effects
What post-processing techniques are you going to need?
Cross-fading? Reverberation? Filters?

Required Assets

These should probably be roughly in order of use!
Visual
Models
Characters
Player
Enemy
Props
Vase
Animations
Player
Idle
Walk
Attack
Hit
Death
Enemy
Idle
Walk
Attack
Hit
Death
Maps
Cell block
Crypt


Audio
Music
Cell block theme
Battle variation
Sounds
Foot Steps
Soft
Hard
Jumping
Lift-off
Landing
Combat
Hit
Block
...


Schedule

A rough list of steps towards release.
Aim for a portion of the milestone every X days/weeks.

Pre-alpha
Player
Obstacles
Basic Enemies
Basic Level Designs
Temporary graphics
Game should be playable and the concept should be roughly defined
Alpha
Advanced obstacles
Advanced enemies
Rough draft graphics/music/sounds
Rough level designs and level-specific assets
Game should be near complete and somewhat optimized
Assets should be roughed out but well-defined
Beta
Complete set of obstacles/enemies
Complete levels
Finished assets
Debug, debug, debug
Optimize, optimize, optimize
Gamma/delta
Release candidates
Finalize debugging
Omega/final!
Done!


Other Notes
blah blah blah additional notes, logs, etc.
