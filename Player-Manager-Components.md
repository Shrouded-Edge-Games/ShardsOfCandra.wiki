# Character Resource Manager
## Overview
This manager is responsible for non-power character resources. This includes health, stamina, and oxygen supply. It is designed to control the view of the UI elements of these resources, as well as modify and store the resource values.
## Milestones
* [Backend Upgrade: Character Managers](https://github.com/Shrouded-Edge-Games/ShardsOfCandra/milestone/8)
## Related Data Structures
* [UI_ResourceValues]()
* [BP_ThirdPersonCharacter]()
* [BP_ThirdPersonController]()
## Graphs
### Main Event Graph
#### Event BeginPlay
Initialize widget for the viewport, store it, the character object, and the controller object.
#### Event Tick
Tick event here handle's regeneration rate of included resources.
#### Event HealOnKeypress_ToRemove
This event allows testers to heal to full by keypress. It is intended to be removed or disabled.
#### Event HealPlayer
This event will heal a player by an amount equal to or less than the parameter passed. The value is clamped to max health to prevent overhealing
#### Event HandleDamage
As the asset component does not have access to the actor handledamage event, this event is called by the character so as to offset that functionality to the relevant component. This event will provide all damage calculations and apply them to character health.
#### Event AddRegen
This event provides two functions currently -  add the passed parameter to current regen amount and set whether the character is currently able to regenerate
#### Event RemoveRegen
This event provides two functions currently -  remove the passed parameter to current regen amount and set whether the character is currently able to regenerate
## Functions
### RegenerateHealth
Function call for the manager to process HP regeneration per tick
### HealToFull
A QOL function to reset player health, will probably remove
### RegenerateStamina
Function call for the manager to process stamina regeneration per tick
### RegenerateResources
Function call for the manager to process other regeneration per tick
### InitAllValues
Set the initial maximum and current to all values managed by the manager
### UpdateHealthBar
Update the UI element for the health bar
## Macros
## Variables
### Current Health
Holds current health value, should be synced at all times with UI
### Current Stamina
Holds current Stamina value, should be synced at all times with UI
### Max Health
Holds maximum health, effects value clamping in other areas of the code as well as the proportion shown on the UI
### Max Stamina
Holds maximum stamina, effects value clamping in other areas of the code as well as the proportion shown on the UI
### My Character
Reference the the character object for easier referencing
### My Controller
Reference the the controller object for easier referencing
### Is Regenerating Health
Controls whether or not the player can regenerate health or heal
### HP Regen
Passive HP regeneration per tick
### Stamina Regen
Passive Stamina regeneration per tick
### Is Regenerating Stamina
Controls whether or not the player can regenerate stamina
### UI Resource Values
Reference to the viewport widget containing the resource UI elements
### Is Dead
Is the character dead.
### Max HP Regen
Clamped value for regen to prevent stacking beyond intended amounts
## Event Dispatchers
# Movement Manager
## Overview
This manager is responsible for all things related to the character's movement. Crouching, Running, Walking, and all things in between. It is currently designed primarily to modify the speed values, as the state machine is a component of the character base asset.
## Milestones
* [Backend Upgrade: Character Managers](https://github.com/Shrouded-Edge-Games/ShardsOfCandra/milestone/8)
## Related Data Structures
* [Player Movement]()
* [BP_ThirdPersonCharacter]()
* [BP_ThirdPersonController]()
## Graphs
### Main Event Graph
#### Event BeginPlay
#### Event Tick

## Functions
## Macros
## Variables
## Event Dispatchers
# Power Manager
## Overview
This manager is responsible for Power resources and functionality. It controls the display of UI elements regarding powers. The storage and actuation of powers will be managed by this asset. Power data structures should have all functionality handled by this manager. These data structures hold the actual information regarding the power itself, rather than the manager itself.
## Milestones
* [Backend Upgrade: Character Managers](https://github.com/Shrouded-Edge-Games/ShardsOfCandra/milestone/8)
## Related Data Structures
* [UI_Powers]()
* [BP_ThirdPersonCharacter]()
* [BP_ThirdPersonController]()
## Graphs
### Main Event Graph
#### Event BeginPlay
#### Event Tick
## Functions
## Macros
## Variables
## Event Dispatchers
# Quest Manager
## Overview
This manager controls the display, storage, and updating of quests and their data structures. This manager will receive the requests for quest creation, updates, and handle completion events. The display will show all tracked objectives in the preliminary display element, and update them in real time. The data structure should handle signaling its own completion (currently completion is checked for by the manager, this does not leverage the event dispatcher functionality), store its own objective values such as required number of items, and be able to update them internally.
## Milestones
* [Backend Upgrade: Character Managers](https://github.com/Shrouded-Edge-Games/ShardsOfCandra/milestone/8)
## Related Data Structures
* [UI_Objectives]()
* [BP_ThirdPersonCharacter]()
* [BP_ThirdPersonController]()
## Graphs
### Main Event Graph
#### Event BeginPlay
#### Event Tick
## Functions
## Macros
## Variables
## Event Dispatchers
# Status Manager
## Overview
This manager is intended to control status effects on the character. This includes interacting with the status effect data structure, make calls to implement the status effect functionality such as damage over time and slows, etc. 
## Milestones
* [Backend Upgrade: Character Managers](https://github.com/Shrouded-Edge-Games/ShardsOfCandra/milestone/8)
## Related Data Structures
* [UI_StatusBar]()
* [BP_ThirdPersonCharacter]()
* [BP_ThirdPersonController]()
## Graphs
### Main Event Graph
#### Event BeginPlay
#### Event Tick
## Functions
## Macros
## Variables
## Event Dispatchers