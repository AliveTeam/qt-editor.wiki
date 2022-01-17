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
***
### DoorBlocker
***
### Dove
***
### BirdPortalExit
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
***
### ScrabRightBound
***
### CreditsController
***
### MovieHandstone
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
***
### FallingItem
***
### BoneBag
***
### SecurityClaw
***
### FootSwitch
***
### SlogHut
***
### SlogSpawner
***
### MainMenuController
***
### Null_63
***
### Scrab
***
### ScrabSpawner
***
### SlurgSpawner
***
### Paramite
***
### ParamiteWebLine
***
### MeatSack
***
### TorturedMudokon
`Kill Switch ID` - Kills the mudokon. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  
`Release Switch ID` - Releases the mudokon. [see common Switch ID knowledge](https://github.com/AliveTeam/qt-editor/wiki/Common-Object-Knowledge#switch-id)  