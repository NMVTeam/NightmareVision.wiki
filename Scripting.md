# Basics
The main way to code your mods in Nightmare Vision is via Haxe scripts. Supported file endings are `.hx`, `.hxs`, and `.hscript`. 
<br>There are a variety of script types in NightmareVision, ranging from note types to states. 
<br><br>Specific information on script types can be found on their respective pages.

## Basic global functions
These functions are typically run across all types of scripts. Below will be a list of basic functions run by most, if not all script types.
***
| Name | When / Where function is ran | Fields? |
| :-: | :-: | :-- |
| `onLoad` | Function is run immediately upon the script being loaded. | No fields provided. |
| `onCreatePost` | Function is run after `super.create();`is called in the script's respective state. | No fields provided. |
| `onUpdate(elapsed:Float)` | Function is run every time the function `update` is called. | `elapsed:Float` is the amount of time (in seconds) that has passed since the last `update` call. |
| `onUpdatePost(elapsed:Float)` | Function is run every time the function `update` is called, specifically after `super.update(elapsed);` is called. | `elapsed:Float` is the amount of time (in seconds) that has passed since the last `update` call. |
| `onDestroy()` | Function is run upon destruction of a state. | No fields provided. |
| `onOpenSubState()` | Function is run whenever the function `openSubState` is run. | No fields provided. |
| `onCloseSubState()` | Function is run whenever the function `close()` is run in a SubState. | No fields provided. |
| `onStepHit()` | Function is run every time a step passes. Only runs if proper song setup is done with `funkin.backend.Conductor`. | No fields provided. |
| `onBeatHit()` | Function is run every time a beat passes. Only run if proper song setup is done with `funkin.backend.Conductor`. | No fields provided. |
| `onSectionHit()` | Function is run every time a section passes. Only run if proper song setup is done with `funkin.backend.Conductor` | No fields provided. |