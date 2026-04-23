THIS PAGE IS IN HEAVY WIP.
<br> BROWSE WITH CAUTION, NOT ALL DOCUMENTATION IS COMPLETE.

# Basics
All modifiers are handled via the class `ModManager`. They are usable in a script by calling `modManager` in a PlayState script.<br><br>Below are some functions you can call from `modManager` to set the values of modifiers.

| Function | Arguments |
| :- | :- |
| `setValue(modName:String, val:Float, player:Int)` | The field `modName` is the mod you're changing the value of.<br><br>The field `target` is the value to set the mod to.<br><br>The field `player` defines which strumline gets this specific value applied.<br>0 - player, 1 - opponent, and so on.<br> Don't input this field, or input as -1, for the modifier to apply to both strumlines.|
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

</details>

<details>
<summary>AlphaModifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_alpha_**<br><br>Changes the opacity of the notes.<br>Values are inverted, so 1 is equal to 0 opacity,<br>and 0 is equal to 1 opacity. |<img width="800" height="450" style="width:100%; height:100%" alt="ezgif-117ee786b133c92f" src="https://github.com/user-attachments/assets/eb7e9dc3-c612-4b70-9a21-fb9c39cb8327" /><br>Worth noting that I made the alpha go up and down in this example gif, this just sets the alpha once.|
| Not worth a full example, but the mods:<br><br>**_noteAlpha_**<br>_**noteSplashAlpha**_<br>_**sustainSplashAlpha**_<br><br>Set the alpha of those specific objects<br>instead of the full strumline & notes. | |
| **_stealth_**<br><br>Changes the opacity & colors of the notes.<br>0-0.5 just changes the color.<br>0.5-1.0 begins to change the opacity of the notes. |<img width="800" height="450" alt="ezgif-11fa42bec10a7ee0" src="https://github.com/user-attachments/assets/6068a2f8-73b7-4d2a-be49-57af0e93a54e" /><br>Worth noting that I made the stealth value go up and down in this example gif, this just sets the stealth once.|
| **_dark_**<br><br>Changes the opacity of the receptors. |<img width="800" height="450" alt="ezgif-1a52001ef4a87c55" src="https://github.com/user-attachments/assets/c851294a-e3b2-4f63-bb53-0970b91279f9" /><br>Worth noting that I made the dark value go up and down in this example gif, this just sets the dark once.|
***
The following mods:
- **_alpha_**
- **_noteAlpha_**
- **_dark_**
- **_noteSplashAlpha_**
- **_sustainSplashAlpha_**

<br>all allow you to specify which object gets the mod applied by appending the ID at the end of the modifier name.
<br>So, if you only wanted the up arrow's note splash to be invisible, you would set `noteSplashAlpha2` to 1.
***

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_hidden_**<br><br>Raises the stealth value as the notes<br>approach the strumline, making them<br>invisible before hitting them.<br><br>You can use **_hiddenOffset_** to adjust<br>the point on the strumline where the modifier<br>activates.| <img width="800" height="450" alt="ezgif-1a1c5a64896a49d6" src="https://github.com/user-attachments/assets/314035a9-952d-471b-b4fc-87e06b850299" />|
| **_sudden_**<br><br>Sets the stealth value of the notes to 1,<br>then lowers them as they approach the strumline,<br> making them _suddenly_ appear.<br><br>You can use **_suddenOffset_** to adjust<br>the point on the strumline where the modifier<br>activates. |<img width="800" height="450" alt="ezgif-119adee4fb838765" src="https://github.com/user-attachments/assets/1541aeb5-ceac-4691-87a5-fbda1709a57f" />|
| **_blink_**<br><br>Stealth value fades in and out,<br>simulating a "blink" in and out of<br>visibility.| <img width="800" height="450" alt="ezgif-11826340d619bb1b" src="https://github.com/user-attachments/assets/1cc0001e-4297-40bf-aa34-2340e9c1e11e" />|

</details>

<details>
<summary>BeatModifier</summary>
</details>