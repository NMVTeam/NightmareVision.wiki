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

## Positioning

<details>
<summary>Basic Positioning</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_transformX_**<br><br>Moves X position of playfield<br>based on modifier value.<br><br>Image has **_transformX_** at 100 on field 0.<br>Field 1 is unchanged. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/ab4d1bb1-9dd2-4f13-8091-96e73a38c3b2" /> |
| **_transformY_**<br><br>Moves Y position of playfield<br>based on modifier value.<br><br>Image has **_transformY_** at 100 on field 0.<br>Field 1 is unchanged. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/ab8fa331-a9ce-4897-8ad9-29e48d6ab912" /> |
| **_transformZ_**<br><br>Moves Z position of playfield<br>based on modifier value.<br><br>Image has **_transformZ_** at 0.1 on field 0.<br>Field 1 is unchanged. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/181b806b-d3ea-402a-a0f4-42fbaa2e35ec" /> |

> Mods above allow you to specify modifiers on specific IDs.<br>Use `transform${ID}X`, `transform${ID}Y` or `transform${ID}Z` for such.<br><br>
For example, setting `transform1X` to `50` will move the down note to the left by 50 pixels.

</details>

<details>
<summary>Column / Field Swap</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_opponentSwap_**<br><br>Swaps the positions of the playfields<br>to the opposite playfield's respective side. | <img width=auto height="450" alt="ezgif-4b042b2b3abba358" src="https://github.com/user-attachments/assets/e453f9bf-5da8-40a0-9d81-48e438aa407d" /> |
| **_flip_**<br><br>Swaps all columns with the<br>opposite direction's column.| <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/bb73e328-f6e2-48c7-b1f4-420296c83ec5" />|
| **_invert_**<br><br>Swaps columns with the<br>column to the side of it.| <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/b5866f26-eabd-41d8-97ab-c65cb886c175" /> |

***
</details>

<details>
<summary>Basic Movement</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_drunk_**<br><br>Moves the notes left and right on<br>a cosine wave.<br><br>You can use <br>**_drunkSpeed_**, **_drunkPeriod_**, and **_drunkOffset_**<br>to adjust the corresponding values.| <img width=auto height=auto alt="ezgif-1e2c4a9f2d4f6621" src="https://github.com/user-attachments/assets/38a4c6c3-aeae-403a-87e6-b99f8a3f3f93" /> |
| **_tipsy_**<br><br>Moves the notes up and down on<br>a cosine wave.<br><br>You can use <br>**_tipsySpeed_** & **_tipsyOffset_**<br>to adjust the corresponding values. |<img width=auto height=auto alt="ezgif-1c5761a09f397733" src="https://github.com/user-attachments/assets/09a54a61-a5f6-4415-922e-d50a820b40f1" />|
| **_tipZ_**<br><br>Moves the notes up and down on the Z axis<br>on a cosine wave.<br><br>You can use<br>**_tipZSpeed_** & **_tipZOffset_**<br>to adjust the corresponding values. |<img width=auto height=auto alt="ezgif-1c0b1d727608b7b3" src="https://github.com/user-attachments/assets/2011cd0c-301d-4d3c-9830-cefaf145dfbd" />|
| **_beat_**<br><br>Moves the fields left & right to<br>the beat of the song.| <img width=auto height=auto alt="ezgif-76f1cc94d8065e1d" src="https://github.com/user-attachments/assets/a776c0de-f5f8-466c-bda4-92b89637de1d" />|
***
</details>

<details>
<summary>Acceleration / Speed</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_boost_**<br><br>Slows the notes down before reaching the receptors,<br>then speeds them up as they approach closer. | <img width=auto height=auto alt="ezgif-1b604c9c55b89aad" src="https://github.com/user-attachments/assets/56803465-82f1-44cc-aac4-6d9775b66b7a" /> |
| **_wave_**<br><br>Notes get faster and slower as they approach the<br>receptors, simulating a somewhat wave like effect.| <img width=auto height=auto alt="ezgif-1bb139f1f2976c59" src="https://github.com/user-attachments/assets/8f45ec3b-0ecd-4c9c-b827-e966fae64fee"/>|
| **_brake_**<br><br>Notes accelerate very fast then<br>slow down as near the receptor.| <img width=auto height=auto alt="ezgif-1216ba9ed727ab1d" src="https://github.com/user-attachments/assets/9b404bc2-c0dd-4bc5-8ee7-d4037eb59ddc"/> |

</details>

## Rotation

<details>
<summary>Note / Receptor Rotation Modifiers</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_confusion_**<br><br>Rotates the receptor & note graphics<br>by inputted degree value.<br><br>Example is using 90. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/7dd365f6-cdbe-43e1-816b-1ca378d3ea4e" />|
| **_noteAngle_**<br><br>Rotates the note graphics<br>by inputted degree value.<br><br>Example is using 90. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/d112dc87-f44d-4714-b70b-60cf9e90c48c" />|
| **_receptorAngle_**<br><br>Rotates the receptor graphics<br>by inputted degree value.<br><br>Example is using 90. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/ec32c9d7-371b-407a-a426-33716e0772e4" />|


> Mods above allow you to specify modifiers on specific IDs.<br>Use `note${ID}Angle`, `receptor${ID}Angle`, and `confusion${ID}` for such.<br>
For example, setting `confusion1` to 90 will make the down's graphics have a 90 degree angle.

***
</details>

<details>
<summary>Playfield Rotation Modifiers</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_localrotateX_**<br><br>Rotates the playfield on the X axis<br>based on the origin (center)<br>of the respective playfield. | <img width=auto height=auto alt="ezgif-44703c25df479391" src="https://github.com/user-attachments/assets/b113607a-2ccc-4c02-b43d-1f535c2150b2" /> |
| **_localrotateY_**<br><br>Rotates the playfield on the Y axis<br>based on the origin (center)<br>of the respective playfield. | <img width=auto height=auto alt="ezgif-4ecd6e38c7585daf" src="https://github.com/user-attachments/assets/97a0acb3-3800-4b25-8ebe-ecfee29aee13" />|
| **_localrotateZ_**<br><br>Rotates the playfield on the Z axis<br>based on the origin (center)<br>of the respective playfield. | <img width=auto height=auto alt="ezgif-431699499189cf86" src="https://github.com/user-attachments/assets/58a5587a-0bb9-4b22-9e0e-dcc70738de67" /> |
| **_centerrotateX_**<br><br>Rotates the playfield on the X axis<br>based on the center<br>of the screen (1280x720). | <img width=auto height=auto alt="ezgif-44703c25df479391" src="https://github.com/user-attachments/assets/b113607a-2ccc-4c02-b43d-1f535c2150b2" /> |
| **_centerrotateY_**<br><br>Rotates the playfield on the Y axis<br>based on the center<br>of the screen (1280x720). | <img width=auto height=auto alt="ezgif-426a8e68947d310c" src="https://github.com/user-attachments/assets/7f9cbd08-72b0-4abc-bef1-0a07f282843c" /> |
| **_centerrotateZ_**<br><br>Rotates the playfield on the Z axis<br>based on the center<br>of the screen (1280x720). | <img width=auto height=auto alt="ezgif-4138174de8610d21" src="https://github.com/user-attachments/assets/494c2cb2-ef8e-42c3-bbc2-ea0ab9951d68" /> |

> Mods above take **radians** as an input instead of degrees.
> <br>To translate your degrees to radians, import `flixel.math.FlxAngle` and multiply your degree by `FlxAngle.TO_RAD`
> <br><br><br>Mods above allow you to specify modifiers on specific IDs.<br>Use `localrotate${ID}X` or `centerrotate${ID}X` for such.<br><br>
For example, setting `centerrotate1X` to `(90 * FlxAngle.TO_RAD)` will rotate the down note by 90 degrees on the X axis..

</details>

## Visibility & Scale
<details>
<summary>Alpha</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_alpha_**<br><br>Changes the opacity of the notes.<br>Values are inverted, so 1 is equal to 0 opacity,<br>and 0 is equal to 1 opacity. |<img width=auto height=auto style="width:100%; height:100%" alt="ezgif-117ee786b133c92f" src="https://github.com/user-attachments/assets/eb7e9dc3-c612-4b70-9a21-fb9c39cb8327" /><br>Worth noting that I made the alpha go up and down in this example gif, this just sets the alpha once.|
| **_stealth_**<br><br>Changes the opacity & colors of the notes.<br>0-0.5 just changes the color.<br>0.5-1.0 begins to change the opacity of the notes. |<img width=auto height=auto alt="ezgif-11fa42bec10a7ee0" src="https://github.com/user-attachments/assets/6068a2f8-73b7-4d2a-be49-57af0e93a54e" /><br>Worth noting that I made the stealth value go up and down in this example gif, this just sets the stealth once.|
| **_dark_**<br><br>Changes the opacity of the receptors. |<img width=auto height=auto alt="ezgif-1a52001ef4a87c55" src="https://github.com/user-attachments/assets/c851294a-e3b2-4f63-bb53-0970b91279f9" /><br>Worth noting that I made the dark value go up and down in this example gif, this just sets the dark once.|
| **_hidden_**<br><br>Raises the stealth value as the notes<br>approach the strumline, making them<br>invisible before hitting them.<br><br>You can use **_hiddenOffset_** to adjust<br>the point on the strumline where the modifier<br>activates.| <img width=auto height=auto alt="ezgif-1a1c5a64896a49d6" src="https://github.com/user-attachments/assets/314035a9-952d-471b-b4fc-87e06b850299" />|
| **_sudden_**<br><br>Sets the stealth value of the notes to 1,<br>then lowers them as they approach the strumline,<br> making them _suddenly_ appear.<br><br>You can use **_suddenOffset_** to adjust<br>the point on the strumline where the modifier<br>activates. |<img width=auto height=auto alt="ezgif-119adee4fb838765" src="https://github.com/user-attachments/assets/1541aeb5-ceac-4691-87a5-fbda1709a57f" />|
| **_blink_**<br><br>Stealth value fades in and out,<br>simulating a "blink" in and out of<br>visibility.| <img width=auto height=auto alt="ezgif-11826340d619bb1b" src="https://github.com/user-attachments/assets/1cc0001e-4297-40bf-aa34-2340e9c1e11e" />|

> Mods above allow you to specify modifiers on specific IDs.<br>Simply append the note ID to the end of either `alpha`, `noteAlpha`, `dark`, `noteSplashAlpha` or `sustainSplashAlpha` for it to work properly.<br> Example, setting `noteAlpha2` to 1 will make the down arrow invisible.
</details>

<details>
<summary>Scale</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_mini_**<br><br>Scales down all field<br>objects by mod value.| <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/dcb39399-e579-4294-938e-3d5eb7242f60" /> |
| **_miniX_**<br><br>Scales down X scale of<br>all playfield objects by mod value.<br><br>The mod **_squish_** does<br>the inverse of miniX, scaling _up_ by<br>mod value instead of down. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/97cd5e1b-c97e-4aec-88de-9db430862545" />|
| **_miniY_**<br>(aka **_stretch_**)<br><br>Scales down X scale of<br>all playfield objects by mod value. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/2decfd99-6b6f-4e25-a76e-616de17d5f51" />|
| **_receptorScaleX_** & **_receptorScaleY_**<br><br>Scales receptor graphics by mod value.<br><br>Example uses *receptorScaleX* | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/a922da04-75c4-4732-8609-198524ad96cf" /> |
| **_noteScaleX_** & **_noteScaleY_**<br><br>Scales note graphics by mod value.<br><br>Example uses *noteScaleX* | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/ae19ae09-ffca-4194-bd7c-f863576c35f3" /> |
| **_noteSplashScaleX_** & **_noteSplashScaleY_**<br><br>Scales note splash graphics by mod value. | i didnt feel like getting an example, i feel like this is self explanatory |
| **_sustainSplashScaleX_** & **_sustainSplashScaleY_**<br><br>Scales sustain splash graphics by mod value. | |

> All mods above have the specified mod at the value `0.5` on Field 0.
> <br>Field 1 was intentionally left untouched to provide a comparison.
> Mods above allow you to specify modifiers on specific IDs.<br>Use `mini${ID}X`, `noteSplash${ID}ScaleX`, `receptor${ID}ScaleX`, `note${ID}ScaleX` for such.<br><br>
For example, setting `noteSplash1ScaleX` to `0.5` will scale the down note splash by 0.5.

</details>

## Path Modifiers

<details>
<summary>Reverse ("Downscroll") Modifier</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_reverse_**<br><br>Reverses the playfield scroll.| <img width=auto height=auto alt="ezgif-3c3e39c8de7314fa" src="https://github.com/user-attachments/assets/035e9ea4-3ccb-40f9-bcfa-5b36499487bd" /><br><br>Mod above allow you to specify on a specific ID.<br>Simply append the note ID to the end for it to work properly.<br> Example, setting `reverse2` to 1 will make the up arrow invisible. |
| **_cross_**<br><br>Reverses the scroll of every 2 receptors,<br>skipping the first. | <img width=auto height=auto alt="ezgif-318a22b360434085" src="https://github.com/user-attachments/assets/5c716129-ff45-486b-97f6-341cae6659d5" /> |
| **_alternate_**<br><br>Reverses the scroll of every other receptor. | <img width=auto height=auto alt="ezgif-329b7ce5b1d29c0e" src="https://github.com/user-attachments/assets/7ae47734-e57f-43bc-bbad-dd86d0b5fa6c" /> |
| **_centered_**<br><br>Centers the playfield on the Y axis. | <img width=auto height=auto alt="image" src="https://github.com/user-attachments/assets/72e9a0e8-02cc-4cae-9b36-b99c2a015db9" /> |

> Important to note that all reverse effects are inverted on downscroll.<br>Setting reverse to 1 on downscroll will make the field appear in upscroll, while having downscroll off will make the field appear in downscroll.
> <br>ALL examples are recorded on upscroll.

</details>

<details>
<summary>Fun Miscellaneous Path Modifiers</summary>

| Mod name & Description | Visual Example |
| :-: | :-: |
| **_infinite_**<br><br>Makes the notes follow a path<br>resembling an infinity sign. | <img width=auto height=auto alt="ezgif-13ec39d0c5bb1a5e" src="https://github.com/user-attachments/assets/aff8cad9-2bed-4cab-981d-08aef7a8cafa" /> |
| **_receptorScroll_**<br><br>Scrolls the playfield up & down<br>and leaves the notes static, creating a<br>sort of "inverse" of the note scrolling.<br><br>Heavily recommend you combine this with the<br>**_sudden_** modifier to limit the amount of notes<br>visible on screen at once.<br>(sudden is used in the example to the right) | <img width=auto height=auto alt="ezgif-32cb0adeaa7ebccc" src="https://github.com/user-attachments/assets/39e31b39-2c62-4e63-9a29-030baa984c4f" /> |

</details>