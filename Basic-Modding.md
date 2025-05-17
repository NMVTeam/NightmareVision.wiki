Here will be explanations of the basic modding in Nightmare Vision.


***
# Creating your mod
In the `content` folder, create a new folder named after your mod.

Data can u add stuff about the meta json plz

***
# Assets (images, sounds, fonts)
Below are some brief explanations of the file organization / formatting of mod folders.

## Images
Any and all `.png` images can be added into your mod folder. Simply create a folder entitled `images`, then place your images in that folder!

## Sounds and Music
Any and all sound files can be added into your mod folder. However, it depends on what type of sound you are adding. 

* If you are adding sound effects, simply put your `.ogg` file in a folder entitled `sounds`.

* If you are adding music (NOT playable songs, only for music that plays in different menus), simply put your `.ogg` file in a folder entitled `music`.

If you are trying to add songs that are played alongside a chart, please refer to the song tab further below.

## Miscellanious
For any other file types like **fonts, scripts, data files, noteskins** and more, simply create a folder named after the file type. Below is an example of every folder compatible within the base mod folders. 

![image](https://github.com/user-attachments/assets/b3fa53be-2839-4de1-aaf6-225fb2c05e01)

***

# Songs
Below are some explanations for the song file formatting.

In order to have your song files be formatted properly, create a folder entitled `songs`. Within that folder, create a sub-folder named after your song.
> ![image](https://github.com/user-attachments/assets/f9efd292-ccaa-498f-b9f0-1ea9d8b45d15)

## Chart files
For your chart to work, it must be a `.JSON` file. Place your chart in your song's folder, and name it after your song.

For different difficulties outside of normal, add a dash and the difficulty into the file name.
> ![image](https://github.com/user-attachments/assets/3933f5d1-b080-491d-9270-99d92032b424)


## Audio files
For your audio files to work, they must be `.ogg` files. Place your song files in your song's folder, and name them as follows:

* Instrumentals should be `Inst`
* Vocals should be `Voices`
* Player vocals should be `Voices-Player`
* Opponent vocals should be `Voices-Opp`

If you do not have player and opponent vocal files in separate files and rather a single file with both vocals, simply create a file titled `Voices` and it should work just the same.

> ![image](https://github.com/user-attachments/assets/03256b14-7779-4cbe-8c33-0e2778b37708)

***

# Characters
Below is some basic information regarding characters.

## Character JSONs
Characters / the editor work like they do in Psych Engine, just put your character files anywhere in the images folder and enter the character editor. 

In the character editor, type the location of your character's assets with the file ending removed.___If your character is a texture atlas, just type the name of the folder location and it should work just fine.___

![Character Editor](https://github.com/user-attachments/assets/78e04ce9-3cb5-45f4-831b-3ef246d5b35b)
![Location of the character's textures](https://github.com/user-attachments/assets/0362c097-acbb-41eb-88da-bbc1dc5db155)

Simply add and offset your animations via the `Animations` tab and you should be good to go! **Make sure your character's animation names are the same as the names in the .XML / Animation.json!**

## Character Scripts
Character scripts work as any other basic PlayState script works, all you have to do is create a script that has the same name as the character's JSON and it should run any time the character is used! 

![Character script and Character JSON side by side.](https://github.com/user-attachments/assets/41c5d96a-f0d2-40dd-af4d-803e98edd969)

***

# Stages
Below are some brief explanations regarding stages.

## Stage File Formatting
To start, make a folder entitled `stages` to place all stage files in.
Stages require two files; **the data file and the script file**.

Stage files are formatted in two separate ways, but both work the same.

***
#### Option one
Create a folder named after your stage. Within that folder, create your data and script files. Name them as such:
* `data.json`
* `script.hx` **OR** `script.lua`

![image](https://github.com/user-attachments/assets/a32bc528-812b-42e1-8289-61227bae6442)

***
#### Option two
Within your stage folder, create your data and script files. Name both of them after your stage.

![image](https://github.com/user-attachments/assets/93d02e78-4069-4864-85d7-2e1935f77b17)


## Scripts
Stage scripts are used to add objects and modify PlayState for every time the stage is used. Stage scripts work as both `.lua` and `.hx` files, simply follow the syntax of the respective language and it should work just fine.

In order for your objects to be added to the stage itself, make sure you add your objects within the `onLoad` function!
> ![image](https://github.com/user-attachments/assets/33912920-4a2f-4619-ae50-0e10c3b64923)

## Data JSONs
The data JSONs control some specific aspects of the script, including but not limited to:

* Character positions
* Camera zoom, speed, and positions
* Toggles

Your data file should look something like this:

![image](https://github.com/user-attachments/assets/290c134f-480b-4097-bf40-9c3aabad6e07)

Below is a list of what the individual variables within the data JSON do / control.

* `isPixelStage` **WARNING, TO BE REMOVED**
* *  Used for specific songs that need a pixelated HUD.

* `boyfriend`
* * Used to position the player character. 
* * Works as an array, with the first variable being X and the second being Y.
* `girlfriend`
* * Used to position the girlfriend character
* `opponent`
* * Used to position the opponent character.
* `hide_girlfriend`
* * Whether or not to add the `girlfriend` character, alongside her group (used for change characters).
* * Set this to `true` if you do not want to use the girlfriend what so ever in the stage.

* `camera_speed`
* * Multiplies the current speed by this variable. 
* `camera_boyfriend`
* * Adds to the camera position of the player character.
* * Works as an array, with the first variable being X and the second being Y.
* `camera_girlfriend`
* * Adds to the camera position of the girlfriend character.
* `camera_opponent`
* * Adds to the camera position of the opponent character.