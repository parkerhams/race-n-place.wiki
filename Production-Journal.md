# 1/31/20 
## Parker: Design, Documentation
This week for "Race 'N Place" (working title), we solidified the game's design and began documenting. 
* Made a Pitch Doc to layout core gameplay and features as a reference for the team going forward
* Held a Standup meeting for the team to discuss tweaks to the game's design and to find the fun
* Coordinated with artist and design teams to gather art references
* Created the Production Journal for everyone to keep track of their progress/goals/struggles/thoughts
* Created Milestone 1 for week 5: Game Alpha
### Goals for Next Week
* Documentation - Pitch Doc, Design Doc, Art Refs - have been recorded and added to GitHub.
* I've sat down with the lead programmer to go over the game's systems and determine which scripts I can work on while they make managers and edits to kart controllers.
* I've worked on the RC Kart script to allow four players to control karts using the Wired Plugin.
 
## Justin
* Created cursors that players can move around during place mode to select what items they want to buy and build on the track.
* Each cursor uses the player's unique color and is transparent so that selected items can be seen in the center.
* Shop items can be purchased and placed by player cursors.

## Cole
Have done:
* Worked on adding kart functionality with the Rewired input package
* Established core game loop and core features for milestones
* Started preliminary level mapping
* Ideated with artists about potential trap designs

Will do:
* Continuing on driving control and feel (Top Priority!!!)
* Making isometric sketches for track layouts (w/ Amanda)


## Dan
* Established color palettes
![](https://66.media.tumblr.com/49fda1555b536e55505d65bd581a7ce2/729be269677caafb-35/s540x810/c57b4ca77db4643fc3b77bae48d3442cf46165cc.png)
![](https://66.media.tumblr.com/1fffd09ed193362160f38b43618d32d1/729be269677caafb-b2/s540x810/778fa021d0ba62109070e16d9afea1a9f37131b5.png)
* Additional character designs
  * Scimitar horned oryx
  * Common crested lizard
* Meet with Parker to talk about UI

### Goals for Next Week
* Finish Oryx and Collared Lizard designs
* Finish preliminary UI designs

## Amanda
* Pinterest Link: https://pin.it/acepdnal4lyyda
* Map design
  * Cole will be sketching some isometric designs for the tracks
  * Refs to look at
  * Waluigi double dash stadium track
  * 70% to 30% track to evi ratio
* Track materials
  * Raised wooden road, boardwalk
  * Sculpted dirt roads
* Possible envi 
  * Debri
  * Sand dunes
  * Some plant life 

### Goals for Next Week
* Continue track layout planning
* Placement of environment objects

## Thorne
* Establish all characters designs and their respective colors.
  * Teal Blue = Oryx
  * Green = Horned Lizard
  * Hot Pink = Rattlesnake
  * Purple = Fennec Fox
![](https://raw.githubusercontent.com/parkerhams/race-n-place/9f370f2bbaabbea604e63fb585aa6ffe52474ffd/Assets/Art/Rattlesnake1.JPG)

### Goals for Next Week
* Have all characters 2D designs done, in collab with Dan

## Issac
* Passed off horny toad concept to Thorne for design finalization
* Going to help Amanda with finalization of map/track layouts/Enviro design
* Rough size comparison, and establishment in maya

![](https://raw.githubusercontent.com/parkerhams/race-n-place/66a484aff164618dfbc34ed58a254adf4347043d/Assets/Art/sizeScale01.PNG)
![](https://raw.githubusercontent.com/parkerhams/race-n-place/66a484aff164618dfbc34ed58a254adf4347043d/Assets/Art/sizeScale02.PNG)
![](https://raw.githubusercontent.com/parkerhams/race-n-place/66a484aff164618dfbc34ed58a254adf4347043d/Assets/Art/sizeScale03.PNG)

### Goals for Next Week
* Finish base Dune Buggy model

# 2/7/20 
## Parker
* Created a terrain to begin testing out level design
* Worked with Cole and Justin on editing cursor behaviors and environment layout
* Imported asset packages like DOTween to help us animate UI more easily

### Goals for Next Week
* Work with Amanda to import Unity terrain brushes for more cohesive textures in the environment/level
* Make sure cursor movement matches the terrain height so there is no clipping and players can see their cursor at all times
* Begin working on a highlight shader to identify each player's cursor, placed traps, and cars

## Justin
* Implemented checkpoint system: as a player passes through checkpoints plotted around the race track, the game keeps track and only allows them to count as crossing the finish line if they've met all the required checkpoints. Includes a system for leniency so that not every single checkpoint is required.
* If the player is going the wrong way (hitting checkpoints in wrong order), it's detected and the player can be informed.
### Goals for Next Week
* Hook up race mode and place mode swaps to other systems

## Cole
* Established basic narrative of the game's world with the artists
* Discussed current iteration of the buggy model with Isaac (see entry)
* Added suspension physics, first [without damping](https://twitter.com/_HoneyCMB/status/1225902793430589440?s=20), then [added damping](https://twitter.com/_HoneyCMB/status/1225935360288546816?s=20)

### Goals for Next Week

## Dan
* Finished character concepts for Oryx and Jackrabbit Host
![](https://66.media.tumblr.com/7bd7c7d141db3bd7b5f7642c5d42bec1/f5fa32d04da191d4-8e/s500x750/e2892d0233725eaec8d99d1e1c45af204294ddaf.jpg)
![](https://66.media.tumblr.com/ccb585fcca76fa363113cd5112beb1ae/f5fa32d04da191d4-ec/s400x600/b6436c5be8614d420ce82de9de1284604f8b3b7e.jpg)

### Goals for Next Week

## Amanda
*Made concept art for the environment design and color scheme. 
### Goals for Next Week

## Thorne
* Created Designs in collaboration with Issac, Amanda, and Dan for all the playable characters (Rattlesnake, Horned Lizard, Fennec Fox, Oryx)

![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Char_FennecFox1.JPG?raw=true) ![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Char_HornedToad1.JPG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Char_Oryx1.JPG?raw=true) ![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Char_RattleSnake1.JPG?raw=true)

### Goals for Next Week

## Issac
Last week I was able to make a partial base for the Dune Buggy model, which wasn't my entire goal, but is what I did definitely hoped for.
![](https://raw.githubusercontent.com/parkerhams/race-n-place/1338def7fe0194cee3457776540dec9e85a08d99/buggyWIP01.PNG)

Over the course of our time working, I was able to complete the base buggy, and took some footage as I worked for marketing purposes. For specific characters, as they are developed, we will add some pieces to the buggies as needed. 
![](https://raw.githubusercontent.com/parkerhams/race-n-place/30d8eee1c59524d5f6fd17cca67a58934db44ae8/Assets/Art/buggyWIP04.PNG)
![](https://raw.githubusercontent.com/parkerhams/race-n-place/30d8eee1c59524d5f6fd17cca67a58934db44ae8/Assets/Art/buggyWIP03.PNG)
![](https://raw.githubusercontent.com/parkerhams/race-n-place/30d8eee1c59524d5f6fd17cca67a58934db44ae8/Assets/Art/buggyWIP02.PNG)

In order to try to make a more cohesive style/more stylized buggy, will begin working on a 2nd iteration, and hopefully begin uv-ing it by next friday

### Goals for Next Week
Finish 2nd iteration buggy
UV Base buggy with intention to texture as able.

# 2/14/20 Happy Valentines!!!
## Parker: 
* Worked with Amanda and THonre to create a complete Asset List / Assign Tasks to the artists for the coming weeks, documented here in the Art Direction wiki page.
* Edited the terrain textures with Amanda to avoid clear tiling
* Worked on the UI Blockout
* Created a 2-page vision doc with clear descriptions of game states and gameplay modes

### Goals for Next Week
* Finish Jumbotron UI block out -- give clear measurements in meters to Art Team
* Sculpt a playable first pass on the level based on Cole's designs and with Amanda's textures 
* Work with Justin to create AND implement the Spike Ball trap behavior. This should affect players in some way.
 
## Justin
* Hooked up various systems together so that they communicate: each time the game switches between race and place mode, it triggers events to be able to inform other systems and let them take their desired actions.
* Implemented timer to start counting down when a mode starts, and force switch to the next mode when it hits 0.

## Cole
Have done:
* Switched from homebrew car physics to using unity's wheelcollider system
* Completed [implementation of new suspension](https://twitter.com/_HoneyCMB/status/1228380006491004928?s=20)
* Hooked up existing input architecture to new car physics implementation

Will do:
* Implement preliminary model into Unity with car physics
* Fine-tune feel of driving with both controls and physics
* Implement multiple cars driveable at once
* Test and get feedback on car feel


## Dan
* 

### Goals for Next Week
* 

## Amanda
* 

### Goals for Next Week
* 

## Thorne
* Created all of the portrait of the characters (Neutral Expression)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Portrait_Fennec.PNG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Portrait_Lizard.PNG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Portrait_Oryx.PNG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Portrait_Snake.PNG?raw=true)

### Goals for Next Week
* I would like to have the spike trap fully modeled and implemented into the game.
* I would like to create a logo and promotional art for the game.
* Punch Trap Modeling?

## Issac
* I wasn't able to work on what I should have last week. I need to catch up.
* During the class time I was able to get assets to Cole so they could test the driving mechanics.
* I also worked on finishing the 2nd iteration of the dune buggy.

### Goals for Next Week
* Finish modelling the additional character pieces for the buggies.
* UV unwrap the base buggy.

# 2/21/20 
## Parker: Design, Documentation

 
## Justin
* 

## Cole
Have done:
* Continued adjusting wheel friction values for feel
* Got sick :(

Will do:
* Focus hard on buggy drive feel. This is top priority for minimum playable game.


## Dan
* 
### Goals for Next Week
* 

## Amanda
* Created main Billboard for the map. Added some small details like nails into it. 
* Worked on muddy substance designer texture for the track
* Helped Issac with texturing the buggy model 

### Goals for Next Week
* Finish mud track Texture
* Finish BillBoard and texture it

## Thorne
* Created The Logo for the Race and Place. Went through a couple iterations, however, it fell on a design that used scrap metal for the back drop of the lettering. We wanted to use a grungy and scratchy font for the title, as it fits with the style of the game.
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/WreckRallyLogo.png?raw=true)
* Created the cactus bomb spike trap model, unwrapped and textured it. It has since been implemented into the game.
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/CactusBomb.JPG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/CactusBombExploded.JPG?raw=true)

### Goals for Next Week
* I would like to have completed work on my personal project for my portfolio. I would like to have the base mesh completed. (8 hours)
* I will created a tire model for set decoration, and the start/finish line model. (8 hours) 

## Issac
* Helped handle sizing issues with the buggy in engine
* Finished UV'ing base chassis
* Finished one texture set for the chassis
* UV'd the wheels
* Wheel textures done
* 3/4 antenna attachments done!

### Goals for Next Week
* Finish the last antenna attachment model
* Finish other character specific attachments
* UV character attachment pieces
* Finish other 3 texture sets for chassis

# 2/28/20 
## Parker
*

###Goals for Next Week
* 
 
## Justin
* 

## Cole
Have done:
* Added anti-roll suspension to Buggy vehicles (Greatly improved driving feel)
  * We feel confident enough in this iteration of player control to call it done for now. We're definitely going to be adjusting the feel of driving throughout the rest of the process but at this point it feels good enough to shift priority.
* Check out a loop around the track [here](https://twitter.com/_HoneyCMB/status/1233526811079913480?s=20)

Will do:
* Starting on more and new track designs. Ideally there will be two to three primary, but my focus right now will be on a single track for Milestone 1
  * Simple features are a no-intersections donut ring with one obvious shortcut and at least one gentle ramp.


## Dan
* 

### Goals for Next Week
* 

## Amanda
*  

### Goals for Next Week
* 

## Thorne
* I have created a few scenery objects that have since been implemented into the game.
* I made and textured the following models
* * Tire
* * Saguaro Cactus
* * Starting Line
* * Chain Link Fence
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Tire.JPG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Scenery%20Cactus%201.JPG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Starting%20Line.JPG?raw=true)
![](https://github.com/parkerhams/race-n-place/blob/master/Assets/Art/Chain%20Link%20Fence.JPG?raw=true)

### Goals for Next Week
* Work on more scenery objects for the scene (Scrap items, barrels) 
* Continue working on my personal project

## Issac
* Finished the three texture sets for the buggies
* Switched goals in order to help be on track for milestone #1
* Finished modelling and texturing the placed oil slick trap
* Made a junked buggy guts model
* Working on junked buggy texture

### Goals for Next Week
* Finish junked buggy texture
* finish modelling and texturing another 1 or 2 environment piece
* texture scrap model
