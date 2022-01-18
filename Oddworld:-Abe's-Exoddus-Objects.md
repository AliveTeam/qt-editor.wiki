todo: add in depth descriptions for object properties 

### Collision
***
### Hoist
***
### Switch
`Action` - [see common Action knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#action)  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
<details>
<summary><code>On Sound</code> - What sound to play when turning the Switch ID on.</summary>

- None
- Well
- Unknown
- Door
- Electric Wall
- Security Orb
- Lift
</details>

<details>
<summary><code>Off Sound</code> - What sound to play when turning the Switch ID off.</summary>

- None
- Well
- Unknown
- Door
- Electric Wall
- Security Orb
- Lift
</details>

<details>
<summary><code>Sound Direction</code> - From which direction you can hear the on/off sound.</summary>

- Left And Right
- Left
- Right
</details>

`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Persist Offscreen` - Whether the Switch should persist offscreen.  
***
### Door
***
### LCDStatusBoard
`Number Of Mudokons` - The number of max mudokons in the current path. The value will update as mudokons get rescued/killed. The max mudokons in the current level/game can be configured by navigating to Edit -> Edit path data.  
`Zulag Number` - Number of the current zulag/tunnel etc.  
`Hide Board` - When enabled the LCDStatusBoard will be invisible.  
***
### BirdPortal
<details>
<summary> <code>Enter Side</code> - From which side abe can enter the portal when <code>Portal Type</code> is set to <code>Abe</code>.</summary>

- Right
- Left
</details>

`Level Destination` - The level where abe should be transported to when `Portal Type` is set to `Abe`.  
`Path Destination` - The path where abe should be transported to when `Portal Type` is set to `Abe`.  
`Camera Destination` - The camera where abe should be transported to when `Portal Type` is set to `Abe`.   
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Movie ID` - What Movie ID to play when `Portal Type` is set to `Abe` and abe enters the portal.  
<details>
<summary><code>Portal Type</code> - This can be a portal for abe which transports you to other locations, workers which allows to rescue regular mudokons and shrykull which will give you the shrykull power after rescueing a certain amount of mudokons (see <code>Mudokon Amount For Shrykull</code> property).</summary>

- Abe
- Worker
- Shrykull
</details>

`Mudokon Amount For Shrykull` - How many mudokons to rescue to obtain the shrykull power.  
`Create Portal Switch ID` -  [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Delete Portal Switch ID` -  [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
***
### Mudokon
***
### ElectricWall
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Start State` - Whether the ElectricWall should start on or off.  
***
### BoomMachine
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Nozzle Side` - In which direction the nozzle should point to.  
`Disabled Resources` - [see common Disabled Resources knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#disabled-resources)  
`Number Of Grenades` - How many grenades abe should get when picking up the grenade.  
***
### Slig
***
### Fleech
***
### EnemyStopper
***
### Teleporter
***
### UXB
***
### LCDScreen
***
### Edge
***
### StatusLight
***
### ShadowZone
***
### WorkWheel
***
### MusicTrigger
`Music Type` - Decides what music should be played when triggered.  
`Triggered By` - The music can be triggered by touching or by using a timer.  
`Music Delay` - How many frames to wait before the music starts playing. The timer starts once the screen has been entered.  
***
### AbeStart
***
### SoftLanding
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
***
### WellExpress
***
### SlamDoor
`Start Shut` - Whether the SlamDoor should start shut or not.  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Flip On Y Axis` - Whether the SlamDoor sprite should be flipped on the Y axis.  
`Delete` - Deletes the SlamDoor once it has been opened.  
***
### HandStone
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Camera ID 1` - First camera to show when using the HandStone.  
`Camera ID 2` - Second camera to show when using the HandStone. Set to 0 to ignore this camera.  
`Camera ID 3` - Third camera to show when using the HandStone. Set to 0 to ignore this camera.  
`Trigger Switch ID` - Enables this Switch ID when the HandStone gets used.  
***
### LaughingGas
`Is Laughing Gas` - If set to `Yes` mudokons will be affected by the LaughingGas otherwise they won't.  
`Laughing Gas Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Red %` - The colour of the LaughingGas in percent.  
`Green %` - The colour of the LaughingGas in percent.  
`Blue %` - The colour of the LaughingGas in percent.  
***
### InvisibleSwitch
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Action` - [see common Action knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#action)  
`Delay` - How long to wait in frames before the Switch ID gets triggered after touching the InvisibleSwitch.  
`Set Off Alarm` - If the alarm should be set off when abe colides with the InvisibleSwitch.  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
***
### Water
***
### GasEmitter
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Colour` - The colour of the gas emitted by the GasEmitter.  
***
### BackgroundAnimation
***
### LiftPoint
***
### PullRingRope
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Action` - [see common Action knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#action)  
`Rope Length` - The length of the rope.  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
<details>
<summary><code>On Sound</code> - What sound to play when turning the Switch ID on.</summary>

- None
- Well Exit
- Ring Unknown Trigger
- Door Effect
</details>

<details>
<summary><code>Off Sound</code> - What sound to play when turning the Switch ID off.</summary>

- None
- Well Exit
- Ring Unknown Trigger
- Door Effect
</details>

<details>
<summary><code>Sound Direction</code> - From which direction you can hear the on/off sound.</summary>

- Left And Right
- Left
- Right
</details>

***
### MultiSwitchController
***
### SecurityOrb
***
### InvisibleZone
Enemies won't see abe if he's within the zone. This object has no properties.   
***
### ContinuePoint
***
### WheelSyncer
***
### LevelLoader
***
### Pulley
The pulley of a lift. This object has no properties.
***
### FlyingSlig
***
### FlyingSligSpawner
***
### DeathDrop
This object has no properties.
***
### SligSpawner
***
### SligLeftBound
***
### SligRightBound
***
### SligPersist
***
### ZSligCover
***
### WellLocal
***
### BrewMachine
***
### Drill
***
### Mine
***
### Slog
***
### ResetSwitchRange
***
### TrapDoor
***
### PathTransition
***
### LiftMover
***
### RockSack
***
### TimerTrigger
***
### MotionDetector
***
### MineCar
***
### ExplosionSet
***
### ColourfulMeter
***
### Alarm
***
### DemoSpawnPoint
***
### SlapLock
***
### Slurg
`Time Until Turning Around` - How long to wait in frames until the Slurg turns around.  
`Start Direction` - In which direction the Slurg should face when getting spawned.  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Switch ID (increment by 1 on death)` - ... 
***
### DoorBlocker
***
### Dove
***
### BirdPortalExit
To link the exit with the `BirdPortal` simply set the `BirdPortal` properties Level/Path/Camera Destination to the camera that contains a `BirdPortalExit`.  
`Exit Direction` - In which direction abe exits the portal.  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
***
### DoorFlame
***
### TrainDoor
***
### Greeter
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Motion Detector Speed` - The speed of the motion detector that is attached to the Greeter.  
`Start Direction` - In which direction the Greeter faces when has been encountered for the first time.  
***
### ScrabLeftBound
When a Scrab walks to the left it can't walk past this object.
***
### ScrabRightBound
When a Scrab walks to the right it can't walk past this object.
***
### CreditsController
***
### MovieHandstone
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Movie Number` - The movie that should be played when using the MovieHandstone.  
`Trigger Switch ID` - Enables this Switch ID when the HandStone gets used.  
***
### MovingBomb
***
### SecurityDoor
***
### CrawlingSlig
***
### SligGetPants
***
### SligGetWings
***
### CrawlingSligButton
***
### Glukkon
***
### GlukkonSwitch
***
### GasCountDown
`Start Timer Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Gas Countdown Time` - The gas countdown time in frames.  
`Stop Timer Switch ID` -  [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
***
### FallingItem
`Start Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Fall Interval` - How many frames to wait before the next falling item starts falling.  
`Max Falling Items` - How many falling items can fall before it stops. Set to 0 for unlimited falling items.  
`Stop Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
***
### BoneBag
***
### SecurityClaw
***
### FootSwitch
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Action` - [see common Action knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#action)  
<details>
<summary><code>Triggered By</code> - By whom the FootSwitch can be triggered.</summary>

- Abe
- Anyone
</details>

***
### SlogHut
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Zzz Interval` - How long to wait in frames until the next snooze particle gets created.  
***
### SlogSpawner
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Max Slogs` - How many Slogs can be spawned before the spawner stops.  
`Max Slogs At A Time` - How many Slogs can be spawned at a time.  
`Start Direction` - In which direction the Slog should face when getting spawned.  
`Slog Spawn Interval` - How many frames to wait before the next Slog gets spawned.  
`Spawner Switch ID` - The Switch ID that activates the spawner. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Listen To Sligs` - Whether the Slogs will listen to sligs or not.  
`Chase Delay` - How long to wait in frames before the Slog starts chasing Abe.  
***
### MainMenuController
This object has no properties.
***
### Null_63
This object has no properties.
***
### Scrab
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Attack Delay` - How long the Scrab will wait before chasing Abe in frames. This won't prevent the Scrab from killing Abe if he's too close.  
`Patrol Type Run Or Walk Chance (6 Max)` - This decides whether the Scrab should run or walk based on RNG.  
`Left Min Delay` - Minimum value of how long the Scrab will wait after hitting the left wall/bounds in frames.  
`Left Max Delay` - Maximum value of how long the Scrab will wait after hitting the left wall/bounds in frames.  
`Right Min Delay` - Minimum value of how long the Scrab will wait after hitting the right wall/bounds in frames.  
`Right Max Delay` - Maximum value of how long the Scrab will wait after hitting the right wall/bounds in frames.  
`Pause After Chase Delay` - How long the scrab should stand still and do nothing after the chase in frames.  
`Disabled Resources` - [see common Disabled Resources knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#disabled-resources)  
`Roar Randomly` - Whether the Scrab should roar randomly when patrolling the area.  
`Persistant` - todo: check me  
`Possessed Max Whirl Attack Duration` - How long a possessed Scrab can do the whirl attack before it stops in frames.  
`Kill Enemy` - todo: check me  
***
### ScrabSpawner
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Attack Delay` - How long the Scrab will wait before chasing Abe in frames. This won't prevent the Scrab from killing Abe if he's too close.  
`Patrol Type Run Or Walk Chance (6 Max)` - This decides whether the Scrab should run or walk based on RNG.  
`Left Min Delay` - Minimum value of how long the Scrab will wait after hitting the left wall/bounds in frames.  
`Left Max Delay` - Maximum value of how long the Scrab will wait after hitting the left wall/bounds in frames.  
`Right Min Delay` - Minimum value of how long the Scrab will wait after hitting the right wall/bounds in frames.  
`Right Max Delay` - Maximum value of how long the Scrab will wait after hitting the right wall/bounds in frames.  
`Pause After Chase Delay` - How long the scrab should stand still and do nothing after the chase in frames.  
`Disabled Resources` - [see common Disabled Resources knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#disabled-resources)  
`Roar Randomly` - Whether the Scrab should roar randomly when patrolling the area.  
`Persistant` - todo: check me  
`Possessed Max Whirl Attack Duration` - How long a possessed Scrab can do the whirl attack before it stops in frames.  
`Kill Enemy` - todo: check me  
`Spawner Switch ID` - The Switch ID that activates the spawner. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Start Direction` - In which direction the Scrab should face when getting spawned.  
***
### SlurgSpawner
`Time Until Turning Around` - How long to wait in frames until the Slurg turns around.  
`Start Direction` - In which direction the Slurg should face when getting spawned.  
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Switch ID (increment by 1 on death)` - ...  
`Spawn Interval` - How long to wait until the next Slurg gets spawned.  
`Max Slurgs` - How many Slurgs can be spawned before the spawner stops.  
`Spawner Switch ID` - The Switch ID that activates the spawner. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
***
### Paramite
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
`Entrance Type` - 
`Alone - Chase Delay` - How long to wait until a single Paramite starts chasing in frames.  
`Surprise Web Delay` - How long to wait until the Paramite comes down after triggering the Switch ID in frames.  
`Meat Eating Time` - How long the Paramite takes to eat the meat in frames.  
`Group - Chase Delay` - How long to wait until multiple Paramites start chasing in frames.  
`Disabled Resources` - [see common Disabled Resources knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#disabled-resources)  
`Surprise Web Switch ID` - [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Hiss Before Attacking` - Whether the Paramite should his before attacking.  
`Delete When Out Of Sight` - Whether to delete the Paramite when it's out of sight/offscreen.  
`Attack Fleeches` - Whether the Paramite attacks fleeches.  
***
### ParamiteWebLine
`Scale` - [see common Scale knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#scale)  
***
### MeatSack
***
### TorturedMudokon
`Kill Switch ID` - Kills the mudokon. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Release Switch ID` - Releases the mudokon. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  