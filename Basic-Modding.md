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

its 1 am im so tired ill do this in the morning