## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of the Single Player Campaign is to gain more materials to be used in the party mode. The goal of the Party Mode Campaign is to build the most superior and stable structure.

#### Gameplay Mechanics
After building a structure given a limit (either time or material), depending on the weather hazard, each material will be scored as well as the parameters of the structure.

#### Level Design
There will be a sidebar on the right with material with the goal and constrictions on the top

[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu, Party Mode Campaign, Single Player Campaign

#### Controls/Input
[describe the control scheme used in the game]
There will be a sidebar with the different materials and possibly different shapes.

#### Classes/SKS
* Classes
  * PartyMode.swift, SinglePlayer.swift, GameScene.swift, GameViewController.swift (default), Material.swift (all properties regarding the materials by using enum), MSButtonNode.swift (default), Score.swift (handles all of the scoring and weather conditions)
* SKS
  * Main Menu.sks, Party.sks, Single.sks


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!,]
Write MVP

#### Week 1
_planing your game_
* Paper Prototyping [7 Hours]
* Work on Game Design Document [5 Hours]

#### Week 2
_finishing a playable build_
* Implement Game Scenes for the 2P Party Mode, 1P Campaign and Main Menu [2 Hours]
* Implement physics for each texture (incl. collisions, contact masks, etc.) [3 Hours]
* Add textures for each material used and their icons [2 Hours]
* Create a sidebar where all texture icons are located [3 Hours]
* Make each icon as a button that when clicked, adds a node for a material [2.5 Hours]
* Implement a Material class which includes an enum which will be used for scoring [1 Day]

#### Week 3
* Add weather hazards using the fields [1 Day]
* Add in animations for the weather hazards [1 Day]
* Implement a scoring mechanism that combines the type of material and the weather hazards [1 Day]
* Add a camera that can be used for a higher ceiling [3 Hours]
* Ensure that all physics are working properly [2 Hours]
* User testing [3 Hours]

#### Week 4
* Finish main gameplay for the 2P Party Mode, if not yet complete [1 Day]
* Work on the 1P campaign [4 Days]
	* Add in some levels [2 Days]
	* Add in some rewards which have new materials and weather conditions to be used in Party Mode [2 Days]

#### Week 5
* Work on polish [4 Days]
	* Add animations and sounds
	* Add in Game Center rewards
	* User Testing
* Ship to App Store

#### Week 6
* Add in unused features

[Back to top ^](#)