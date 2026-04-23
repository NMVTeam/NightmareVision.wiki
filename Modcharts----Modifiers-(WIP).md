THIS PAGE IS IN HEAVY WIP.
<br> BROWSE WITH CAUTION, NOT ALL DOCUMENTATION IS COMPLETE.

# Basics
All modifiers are handled via the class `ModManager`. They are usable in a script by calling `modManager` in a PlayState script.<br><br>Below are some functions you can call from `modManager` to set the values of modifiers.

| Function | Arguments |
| :- | :- |
| `setValue(modName:String, val:Float, player:Int)` | The field `modName` is the mod you're changing the value of.<br><br>The field `val` is the value to set the mod to.<br><br>The field `player` defines which strumline gets this specific value applied.<br>0 - player, 1 - opponent, and so on.<br> Don't input this field, or input as -1, for the modifier to apply to both strumlines.|
| `queueSet(step:Float, modName:String, target:Float, player:Int)` | The field `step` defines when a modifier value changes, corresponding to a song's `curStep` value. <br><br>The field `modName` is the mod you're changing the value of.<br><br>The field `target` is the value to set the mod to.<br><br>The field `player` defines which strumline gets this specific value applied.<br>0 - player, 1 - opponent, and so on.<br> Don't input this field, or input as -1, for the modifier to apply to both strumlines. |
| `queueEase(step:Float, endStep:Float, modName:String, target:Float, style:String = 'linear', player:Int = -1, ?startVal:Float)` | This function eases a modifier's value to a specified value.<br><br>The field `step` defines when to start the eased modifier value change, corresponding to a song's `curStep` value.<br><br>The field `endStep` defines when to end the eased modifier value change, corresponding to a song's `curStep` value. <br><br>The field `modName` is the mod you're changing the value of.<br><br>The field `target` is the value to set the mod to.<br><br>The field `style` is the type of easing to use. Any [`FlxEase`](https://api.haxeflixel.com/flixel/tweens/FlxEase.html) types work, simply input them as a string.<br>For example, inputting `"backOut"` will use the `FlxEase` type of `backOut`. <br><br>The field `player` defines which strumline gets this specific value applied.<br>0 - player, 1 - opponent, and so on.<br> Don't input this field, or input as -1, for the modifier to apply to both strumlines.

# Modifiers
Below are dropdowns containing information on existing modifiers with the modchart system. Each explains what the modifier does, provides a visual example, and does the same for all submods.

<details>
<summary>AccelModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_boost_**<br><br>Slows the notes down before reaching the receptors,<br>then speeds them up as they approach closer. | <img width="800" height="450" alt="ezgif-1b604c9c55b89aad" src="https://github.com/user-attachments/assets/56803465-82f1-44cc-aac4-6d9775b66b7a" /> |
| **_wave_**<br><br>Notes get faster and slower as they approach the<br>receptors, simulating a somewhat wave like effect.| <img width="800" height="450" alt="ezgif-1bb139f1f2976c59" src="https://github.com/user-attachments/assets/8f45ec3b-0ecd-4c9c-b827-e966fae64fee"/>|
| **_brake_**<br><br>Notes accelerate very fast then<br>slow down as near the receptor.| <img width="800" height="450" alt="ezgif-1216ba9ed727ab1d" src="https://github.com/user-attachments/assets/9b404bc2-c0dd-4bc5-8ee7-d4037eb59ddc"/> |
***
</details>

<details>
<summary>AlphaModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_alpha_**<br><br>Changes the opacity of the notes.<br>Values are inverted, so 1 is equal to 0 opacity,<br>and 0 is equal to 1 opacity. |<img width="800" height="450" style="width:100%; height:100%" alt="ezgif-117ee786b133c92f" src="https://github.com/user-attachments/assets/eb7e9dc3-c612-4b70-9a21-fb9c39cb8327" /><br>Worth noting that I made the alpha go up and down in this example gif, this just sets the alpha once.|
| **_stealth_**<br><br>Changes the opacity & colors of the notes.<br>0-0.5 just changes the color.<br>0.5-1.0 begins to change the opacity of the notes. |<img width="800" height="450" alt="ezgif-11fa42bec10a7ee0" src="https://github.com/user-attachments/assets/6068a2f8-73b7-4d2a-be49-57af0e93a54e" /><br>Worth noting that I made the stealth value go up and down in this example gif, this just sets the stealth once.|
| **_dark_**<br><br>Changes the opacity of the receptors. |<img width="800" height="450" alt="ezgif-1a52001ef4a87c55" src="https://github.com/user-attachments/assets/c851294a-e3b2-4f63-bb53-0970b91279f9" /><br>Worth noting that I made the dark value go up and down in this example gif, this just sets the dark once.|
| **_hidden_**<br><br>Raises the stealth value as the notes<br>approach the strumline, making them<br>invisible before hitting them.<br><br>You can use **_hiddenOffset_** to adjust<br>the point on the strumline where the modifier<br>activates.| <img width="800" height="450" alt="ezgif-1a1c5a64896a49d6" src="https://github.com/user-attachments/assets/314035a9-952d-471b-b4fc-87e06b850299" />|
| **_sudden_**<br><br>Sets the stealth value of the notes to 1,<br>then lowers them as they approach the strumline,<br> making them _suddenly_ appear.<br><br>You can use **_suddenOffset_** to adjust<br>the point on the strumline where the modifier<br>activates. |<img width="800" height="450" alt="ezgif-119adee4fb838765" src="https://github.com/user-attachments/assets/1541aeb5-ceac-4691-87a5-fbda1709a57f" />|
| **_blink_**<br><br>Stealth value fades in and out,<br>simulating a "blink" in and out of<br>visibility.| <img width="800" height="450" alt="ezgif-11826340d619bb1b" src="https://github.com/user-attachments/assets/1cc0001e-4297-40bf-aa34-2340e9c1e11e" />|

> Mods above allow you to specify modifiers on specific IDs.<br>Simply append the note ID to the end of either `alpha`, `noteAlpha`, `dark`, `noteSplashAlpha` or `sustainSplashAlpha` for it to work properly.<br> Example, setting `noteAlpha2` to 1 will make the down arrow invisible.
***
</details>


<details>
<summary>BeatModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_beat_**<br><br>Moves the fields left & right to<br>the beat of the song.|<img width="800" height="450" alt="ezgif-10af29e9f9c2a1ed" src="https://github.com/user-attachments/assets/f70f8232-a34d-42f5-8ecf-2e0c540f49b6" />|
***
</details>

<details>
<summary>ConfusionModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_confusion_**<br><br>Rotates the receptor & note graphics<br>by inputted degree value.<br><br>Example is using 90. | <img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/7dd365f6-cdbe-43e1-816b-1ca378d3ea4e" />|
| **_noteAngle_**<br><br>Rotates the note graphics<br>by inputted degree value.<br><br>Example is using 90. | <img width="315" height="450" alt="image" src="https://github.com/user-attachments/assets/d112dc87-f44d-4714-b70b-60cf9e90c48c" />|
| **_receptorAngle_**<br><br>Rotates the receptor graphics<br>by inputted degree value.<br><br>Example is using 90. | <img width="315" height="450" alt="image" src="https://github.com/user-attachments/assets/ec32c9d7-371b-407a-a426-33716e0772e4" />|


> Mods above allow you to specify modifiers on specific IDs.<br>Use `note${ID}Angle`, `receptor${ID}Angle`, and `confusion${ID}` for such.<br>
For example, setting `confusion1` to 90 will make the down's graphics have a 90 degree angle.
***
</details>

<details>
<summary>DrunkModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_drunk_**<br><br>Moves the notes left and right on<br>a cosine wave.<br><br>You can use <br>**_drunkSpeed_**, **_drunkPeriod_**, and **_drunkOffset_**<br>to adjust the corresponding values.| <img width="800" height="450" alt="ezgif-1e2c4a9f2d4f6621" src="https://github.com/user-attachments/assets/38a4c6c3-aeae-403a-87e6-b99f8a3f3f93" /> |
| **_tipsy_**<br><br>Moves the notes up and down on<br>a cosine wave.<br><br>You can use <br>**_tipsySpeed_** & **_tipsyOffset_**<br>to adjust the corresponding values. |<img width="800" height="450" alt="ezgif-1c5761a09f397733" src="https://github.com/user-attachments/assets/09a54a61-a5f6-4415-922e-d50a820b40f1" />|
| **_tipZ_**<br><br>Moves the notes up and down on the Z axis<br>on a cosine wave.<br><br>You can use<br>**_tipZSpeed_** & **_tipZOffset_**<br>to adjust the corresponding values. |<img width="800" height="450" alt="ezgif-1c0b1d727608b7b3" src="https://github.com/user-attachments/assets/2011cd0c-301d-4d3c-9830-cefaf145dfbd" />|
***
</details>

<details>
<summary>SwapModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_flip_**<br><br>Swaps all columns with the<br>opposite direction's column.| <img width="300" height="415" alt="image" src="https://github.com/user-attachments/assets/bb73e328-f6e2-48c7-b1f4-420296c83ec5" />|
| **_invert_**<br><br>Swaps columns with the<br>column to the side of it.| <img width="300" height="415" alt="image" src="https://github.com/user-attachments/assets/b5866f26-eabd-41d8-97ab-c65cb886c175" /> |

***
</details>

<details>
<summary>InfinitePathModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_infinite_**<br><br>Makes the notes follow a path resembling<br> an infinity sign. | <img width="800" height="450" alt="ezgif-13ec39d0c5bb1a5e" src="https://github.com/user-attachments/assets/aff8cad9-2bed-4cab-981d-08aef7a8cafa" />|
</details>