***
| Table |
|:---:|
| [Controls](#controls) |
| [Menu](#menu) |
| [Options](#options) |
| [Scene](#scene) |
| [Credits](#credits) |
| [Cheats](#cheats) |
| [Properties](#properties) |
| [Limitation](#limitation) |
***

# Controls
* ### Computer
  * Arrowkeys
    * Menu interaction
    * Player movement
  * CTRL_RIGHT
    * Intro skip / Menu validation
    * Player attack
  * P: Game pause
  * ESC: Ask for exit, ESC again will exit, CTRL_RIGHT will cancel


* ### Android
  * Menu / Intro
    * Validation / Skip: Double touch screen
    * Go up: Touch screen upper part
    * Go down: Touch screen lower part
    * Go left: Touch screen left part
    * Go right: Touch screen right part
  * Player
    * J: Jump
    * F: Attack
    * <: Move left
    * \>: Move right
    * \\/: Crouch

# Menu
## Main
[[/manual/main.png]]

* Change with vertical direction
* Press fire to validate

| Label | Description |
| :---: | --- |
| **Start game** | Will start a new game |
| **Options** | Go to options menu |
| **Introduction** | Launch introduction scene |
| **Quit** | Terminate application |

## Options
[[/manual/options.png]]

* Change with vertical direction
* Choose option with horizontal direction
* Press fire to validate on **Done**

| Label | Description |
| :---: | --- |
| **Difficulty** | Change game difficulty (**Normal**: default, **Hard**: Alternative stages, **Lionhard**: Enemies with twice health) |
| **Joystick** | Joystick configuration (**1 button**: jump with direction, **2 buttons**: jump with button) |
| **Soundtest** | Press fire to play music |
| **Done** | Go back main menu |

# Scene
[[/manual/scene.png]]
1. Health
   * Bright red: remaining
   * Dark red: lost
   * White: to be unlocked with 99 **Talisment**
2. Talisment
   * Current talisment count.
   * Reset to 0 after 99.
3. Life
   * Remaining life before game credits
   * If no more credits available, it goes to main menu
4. Player
5. Monster

# Credits
[[/manual/credits.png]]

* Choose with horizontal direction
* Press fire to validate

| Label | Description |
| :---: | --- |
| **Yes** | Continue to last level lost |
| **No** | Go to main menu |

# Cheats
Same as original : move down, press "pause", CTRL + PAGE_DOWN
Screen will shake
* CTRL_RIGHT: free fly with mouse (pc) / directional keys
* F1-F10 & 1-5: Stage jump

# Properties
You can customize game properties, but it has no be yet fully tested with all configurations.
* Open lionheart JAR with 7zip or alternative (even windows unzip should work)
* Navigate to com\b3dgs\lionheart\
* Open lionheart.properties
* Modify values
* Replace with yours

It is possible to play wide screen (16:9), even extra wide (21:9).
Simply change resolution.width & resolution.height.
Example, original game as widescreen (16:9) with: resolution.width=853 resolution.height=480

# Limitation
* No fullscreen support for the moment
* No joypad
* Only (pc) keyboard with arrowkeys and CTR_L and (android) virtual keyboard