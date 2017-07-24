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
* Game Design Document

#### Week 2
_finishing a playable build_
* To make a build where building and scoring is implemented
* Complete Game Scenes
* Functionality
*Drag one or two diff shapes

#### Week 3
* Work on party mode
* Flesh out Gameplay
* Add hazards
* Implement scoring mechanism

#### Week 4
* Finish work on party mode
* Polish gameplay
* No weird physics implemented
* higher ceiling

#### Week 5
_starting the polish_
* Work on polish/Work on Single Player Mode (opt)
* Add animations, sounds, full polish
* Ship to App Store

#### Week 6
_submitting to the App Store_
* Submit to App Store
* Polish, Add different mode

[Back to top ^](#)