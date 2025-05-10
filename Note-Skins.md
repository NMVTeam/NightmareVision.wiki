On this page you will find information regarding how Nightmare Vision handles different note skins. You will find that note skins are handled *very* different to other engines, so read this if you ever come across some confusion or trouble!


# Basics
To start, in any song, press 9 to enter the Note Skin Editor.

![image](https://github.com/user-attachments/assets/a16208f8-aae2-48a4-990f-8b95f5c88267)

In the editor, there are three separate modes. **Strums, Splashes, and Notes**. You can switch between the three by pressing `TAB` on your keyboard.

You can move the camera position by pressing `I, J, K, L` on your keyboard, and you can change the zoom of the camera by pressing `Q` and `E`.

![ezgif-8f36a23eb9de18](https://github.com/user-attachments/assets/dac22468-d0b1-4d45-9695-d49ac5bc4e88)
![ezgif-8387a38f77a6f7](https://github.com/user-attachments/assets/559e4caf-0ca9-4d7b-a28d-8f3cf23aec32)

You can reset the camera position / zoom by changing tabs, or pressing `R` on your keyboard.

# Textures & General Settings
In the UI box in the top right, there is a tab entitled `Textures & Settings`. This tab controls texture files for the **strums, notes, and note splashes**, along with other settings like the **skin name, key count, and quant controls**. Below are instructions on what each box means, what they do, and what to do with them.

## Dropdown
The dropdown displays all currently available note skins. 
> ![image](https://github.com/user-attachments/assets/a9dba344-327f-4d27-8a9c-126edb5557ba)

To change which skin you are currently editing, simply click on which ever skin name you want to change to. 
> ![ezgif-896c065fdd1759](https://github.com/user-attachments/assets/f0253d1d-5753-480f-aa48-339dc1b357c3)

## Texture text fields
The text fields control the respective textures for their title. 
> ![image](https://github.com/user-attachments/assets/9045bb87-2364-4cb0-ab35-c601c947447f)

Change what is in the text field to change its texture, then press `Reload Textures` to change the texture.
> ![ezgif-8aba3b51d6042a](https://github.com/user-attachments/assets/65e151e1-1e1f-4c04-bf82-9287d7098ef1)
> > **NOTE:** When you click `Reload Textures`, a small popup will appear warning you about the textures. This is so you can double check your text fields to be sure your names are valid and do not lead to a non-existant path. Simply press `OK` to move past this message and reload the textures,

> > ![image](https://github.com/user-attachments/assets/87c446ba-7d9b-40f7-a8f7-be69d7d5cdf9)

## Key / Lane counter
These counters are used to control how many keys/lanes are displayed and/or used in your note skin. 

### Key counter
Adding to the key counter adds another key into your note skin. The respective key is only used if your note skin is used on a song with the same amount of keys, so there is no need to make multiple note skins off of the same sprite sheet just to control the amount of keys.

When adding another key, it will copy your first key's animation to prevent a crash. Simply edit the animations via the `Animation` tab in order to correct such. 
> ![ezgif-8532b4d42236cb](https://github.com/user-attachments/assets/b6304931-f064-473a-9177-f4da5603036c)

### Lane counter
Adding to the lane counter displays another lane, and its texture relies on the Opponent texture (if the player and opponent textures are different).
> ![ezgif-86eabdb655d3c2](https://github.com/user-attachments/assets/d2649d73-6d1d-481f-8afc-76a0a61a6b92)

# Quant Settings
## Assets
For your quant skin to be properly colored in game, make sure your note assets are colored to match RGB 255, 0, 0.
> ![image](https://github.com/user-attachments/assets/eb7bb759-852d-46f6-801d-b1bf74c6b80a)


## Enabling a Quant Skin Variant
To enable a quant skin variant, go to the `Textures & Settings` tab and enable `HAS quants`.
> ![image](https://github.com/user-attachments/assets/d0f24c29-d113-4e90-9cdb-4c283b242f82)

## Quant skin variant
For your quant skin to load in game, make sure your skin has the prefix `QUANT` before the file name.
> ![image](https://github.com/user-attachments/assets/7c107945-ba6b-4e57-a8e1-b7c6ca9217fa)

Make sure `IS quants` check box is checked in the `Textures & Settings` tab.
> ![image](https://github.com/user-attachments/assets/83a21ff6-c740-4c79-b7f6-f8418886191e)

# Pixel Settings
Head over to the `Pixel Settings` tab in the UI box in the top right. You will see a variety of options.
> ![image](https://github.com/user-attachments/assets/fe52ba6b-0d61-4325-87b1-e0e38e41663e)
 
Below will be some explanations of what each option does, and how it affects your note skin. 

## Pixel Notes
This checkbox controls whether or not your notes are based off of a pixel sprite sheet instead of a sheet with a `.XML` file. 

For your changes to load, hit the `Reload Textures` button in the `Textures & Settings` tab. 

## Pixel Sustain Texture Suffix
Pixel notes have two separate images they load; one with the receptors and notes, and another with the sustains / sustain ends. For your sustains to properly load, they **must** have the same file name as the notes image but with a suffix at the end. This text field controls what that suffix will be.
> ![image](https://github.com/user-attachments/assets/2029885f-1184-47bd-93b3-2e5abdcec492)
> ![image](https://github.com/user-attachments/assets/7303b371-ba76-4463-bdde-ab7e6e7bc561)

## Width / Height division factor
When pixel notes are added, their animations are added based on how the image can be divided. You will want your `width division factor` to be the amount of keys that line up on the image horizontally, and you will want your `height division factor` to be the amount of frames that go down.
> ![image](https://github.com/user-attachments/assets/cda695ca-5d04-4858-af3b-abc0395c6ce4)

> ![image](https://github.com/user-attachments/assets/fc24886a-6105-4d51-87dc-4a07c2151053)

For your changes to load, hit the `Reload Textures` button in the `Textures & Settings` tab. 

## Anti-Aliasing
This controls whether your notes have Anti-Aliasing or not.

For your changes to load, hit the `Reload Textures` button in the `Textures & Settings` tab. 

#### Enabled
> ![image](https://github.com/user-attachments/assets/6490a0a2-1840-484e-94e3-cab53a7b2619)
#### Disabled
> ![image](https://github.com/user-attachments/assets/c546c779-ab39-44c1-8ec0-815cda8400e0)


# Strums

## Basics
When in the strums editing mode, you can click on the individual strums to select them. When selected, you can press `W` and `S` to scroll through the separate animations.

> ![ezgif-84161e9a0aa532](https://github.com/user-attachments/assets/f3519264-b0b2-488a-b8b3-c783fb10ef74)

When an animation is selected, you can press the arrow keys to offset the specific animation in the direction pressed. If you hold shift while pressing arrow keys, it will shift the arrows 10 pixels instead of 1 pixel.

> ![ezgif-8f02f39dc9aacf](https://github.com/user-attachments/assets/e05893d0-33ee-4717-8aa9-740c8b256d72)

To the right of the screen, there is a text field that displays the names of every animation and their offsets. The text field updates as you shift each animation. 

> ![image](https://github.com/user-attachments/assets/ede288d1-fb6f-4318-9562-abe2dbce469f)

## Adding Animations
To add animations, click on the animation tab in the UI box in the top right. Type the new animation name in the `Animation Name` field, and type the animation name on the skin's XML in the `Animation on .XML / .TXT file` box.

You can ignore the `color` field, that is only used for notes.

> ![image](https://github.com/user-attachments/assets/0a3a8d39-50dc-45f7-af4c-5aef1cab65c6)

Click the `Add/Update` button to add the animation. Once added, the new animation should appear in the dropdown box above.

> ![image](https://github.com/user-attachments/assets/56491e2a-9994-4a5f-8e57-cb762e82cb59)


## Removing animations

Select the animation you want to remove from the dropdown. Then, click the `Remove` button. The animation should then be removed.

> ![ezgif-8569aefa7e0728](https://github.com/user-attachments/assets/dd7f79d5-ee8b-4474-93da-8d1553f0f006)


# Splashes
## Basics
When in the splash editing mode, you can click on the strums below to select the splash. When clicked, the splashes will play their animation and will be marked as selected. 
> ![ezgif-2caad1839689ab](https://github.com/user-attachments/assets/93bbca42-ccbd-4aeb-96c0-aabd849fb03e)

When a splash is selected, you can press the arrow keys to offset the specific animation in the direction pressed. If you hold shift while pressing arrow keys, it will shift the arrows 10 pixels instead of 1 pixel.
> ![ezgif-20963a4f93adf3](https://github.com/user-attachments/assets/21a9ab65-99be-4356-a4c9-132a5a72ea00)

To the right of the screen, there is a text field that displays the currently selected splash. 
> ![image](https://github.com/user-attachments/assets/85739308-593a-41c5-bb95-ba2c4000a723)

## Adding splashes
To add a note splash animation, go to the `Animation` tab in the UI box. In the `Animation Name` text box, type `note` and then a number corresponding to which note the splash belongs to. Then, in the `Animation on .XML / .TXT file` box, type the animation name from the .xml / .txt

You can ignore the `color` field, that is only used for notes.
> ![image](https://github.com/user-attachments/assets/65352879-da1d-41ea-bef8-08c101617c18)

Click the `Add/Update` button to add the animation. Once added, the new animation should appear in the dropdown box above. 
> ![image](https://github.com/user-attachments/assets/d2f995ab-3849-4dfe-9353-e1348a73cbf3)

If your splash belongs to a key above 4, you will need to add another key for your splash to display in the editor. You can do this by clicking the `+` sign on the `Key Count` stepper in the Textures & Settings tab, then clicking on the newly added key. 

## Removing splashes
Select the animation you want to remove from the drop down. Then, click the `Remove` button. The animation should then be removed. 
> ![ezgif-22946a4908755a](https://github.com/user-attachments/assets/ed1ffadf-7875-46e6-a741-f85bba09c3ff)

# Notes
## Basics
When in the note editing mode, you can click individual notes to select them. When selected, you can press the arrow keys to offset the snote in the direction pressed. If you hold shift while pressing arrow keys, it will shift the arrows 10 pixels instead of 1 pixel.
> ![ezgif-8f471257e2cc84](https://github.com/user-attachments/assets/19ed6d56-eef9-41ad-9fc4-23eabde2c433)

To the right of the screen, there is a text field that displays the name of the currently selected note and its offsets.. The text field updates as you shift the selected note / select another note.
> ![image](https://github.com/user-attachments/assets/64c19438-c732-47e3-8af0-2e15bf018326)

## Changing animations
To change a note animation, select the note by clicking on it. Then, click on the `Animations` tab in the UI box in the top right. There should be a drop down with three options, `scroll`, `hold,` and `holdend`.
> ![image](https://github.com/user-attachments/assets/bf18d9c9-7d00-44fd-97fb-3923a4acd55d)

To change the animation, simply change the value in the `Animation on .XML / .TXT file` to what you need, and then click `Add/Update`.
> ![ezgif-62898ca8030e76](https://github.com/user-attachments/assets/5ccd526d-7b89-44f8-a769-1d49fd6e902a)

## Handling extra keys
For new keys, head over to the `Textures & Settings` tab, and click the `+` sign on the key count stepper. If you want to remove a key, just click the `-` sign on the key count stepper.
> ![image](https://github.com/user-attachments/assets/af5a6669-ac7c-4cb0-8a83-a6dc4f5cca8a)

This should make a new key in the visible lane. Follow the instructions in the `Changing Animations` tab to change it's animations.
> ![image](https://github.com/user-attachments/assets/d5a4f8af-cca4-445e-bc83-0f1ee41c868b)
