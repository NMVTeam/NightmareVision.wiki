Below is some basic modding examples with things like stage creation and scripting. 

# Making a stage

To make a stage, you will have to make two files with the same name, one being `.hx` and the other being `.json`

**Here is an example of a stage script:**
```haxe
function onLoad() {
    var bg:FlxSprite = new FlxSprite(-600, -200);
    bg.loadGraphic(Paths.image("stageback"));
    add(bg); 

    var stageFront:FlxSprite = new FlxSprite(-600, 600);
    stageFront.loadGraphic(Paths.image("stagefront"));
    add(stageFront);

    var stageCurtains:FlxSprite = new FlxSprite(-600, -300);
    stageCurtains.loadGraphic(Paths.image("stagecurtains"));
    foreground.add(stageCurtains);
}
```

The function `onLoad()` is run when the `Stage` object is created in PlayState. This should mostly be used to make and place objects for your stage.
The `foreground` group is added above the character objects in PlayState. Simply do `foreground.add(`your object here`);` and it should show up above the characters.

```json
{
	"defaultZoom": 0.9,
	"isPixelStage": false,

	"boyfriend": [770, 100],
	"girlfriend": [400, 130],
	"opponent": [100, 100],
	"hide_girlfriend": false,

	"camera_boyfriend": [0, 0],
	"camera_opponent": [0, 0],
	"camera_girlfriend": [0, 0],
	"camera_speed": 1
}
```

The JSON for the stage carries a lot of important data for PlayState. 

The fields of `boyfriend`, `girlfriend` and `opponent` all handle the positions of their respective characters, and the field `hide_girlfriend` will determine whether or not the `girlfriend` object is created in PlayState.

`defaultZoom` handles the Camera Zoom that `camGame` defaults to.

The `camera_` variables handle how much is added or subtracted from the respective character's camera focus value.

The `camera_speed` value changes how fast the camera moves positions from character to character.

# Making a script

To have a script run, either add it to the scripts folder to have it run on every song, or put it in the song's data folder to have it run on only that song. 

The scripts and stages use the PlayState specific functions, and all of those are listed below.

# Functions 

Below will list every function run for in-song scripts. All stage, event and song scripts have these functions available.

**`onAddSpriteGroups()`**

> This function is run when the stage, player groups, and stage foreground are added. To stop these objects from being added (for re-ordering), make the function return `Function_Stop`


**`onCreate()`**

> This function is run when PlayState is created, and before `super.create()` is called.

**`onCreatePost()`**

> This function is run when PlayState is created, and after `super.create()` is called. 


**`onStartCountdown()`**

> This function is run when the countdown begins before a song. To stop the countdown and song from beginning, make the function return `Function_Stop`.

**`preReceptorGeneration()`**

> This function is run before the player and opponent strum-lines are created.

**`postReceptorGeneration(isStoryMode, skipArrowStartTween)`**

> This function is run after the player and opponent strum-lines are created. The variable `isStoryMode` is a bool that returns whether the player is in story mode, and the `skipArrowStartTween` is a bool that returns whether to skip the arrows fading in and downwards at the start of the song.


**`preModifierRegister()`**

> This function is run before the Mod-Manager's Modifiers are registered.


**`postModifierRegister()`**

> I think you can guess

**`onCountdownTick(tick)`**

> This function is run every time the countdown.. counts.. down. The `tick` value is an integer that equals which goes up by one every time the function is run. 


**`onSongStart()`**

> This function is run when PlayState's song has begun.

**`eventEarlyTrigger(eventName, value1, value2)`**

> This function is run on the creation of PlayState, and runs every time the corresponding event is used in the song. This is mostly used to preload events that use assets not already created. 

ill continue later, its 1am again