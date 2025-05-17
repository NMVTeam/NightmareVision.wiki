# Basics
The main way to code your mods in Nightmare Vision is via `.hx` scripts. `.LUA` also works in some cases (stages, song scripts) but is not fully functional in all areas.
> In future updates, `.LUA` files will likely be supported for all methods of scripting   

There are a variety of scripts used in Nightmare Vision, these include **Stages, Song scripts, and Menus**. Below will be explanations of how these scripts work and how to work in them.

## File Naming
Depending on your script type, you can name it whatever you please. If you are intending to use the haxe language in your scripts, end your script with either `.hx`, `.hxs`, or `.hscript`. If you intend to use the LUA language, end your script with `.lua`.
> NOTE: `.lua` files only currently work for song & stage scripts.

## Importing 
If you want to import a file from the source or installed haxelibs, simply type `import` then the file's location (just as you would in source)
> `import funkin.states.MainMenuState;`

## Basic global functions
These functions are typically run across all types of scripts. Below will be a list of basic functions run by all script types.
***
### `onCreate()`
This function is run whenever the current state is created.
### `onCreatePost()`
This function is run after the `super.create()` call in the `create` function of the current state.
***
### `onUpdate(elapsed:Float)`
This function is run every frame update.
### `onUpdatePost(elapsed:Float)`
This function is run after the `super.update(elapsed)` call in the `update` function of the current state.
***
### `onStepHit(curStep:Int)`
This function is run every time a step is hit in the currently loaded song. The `curStep` variable reflects the current step in the song being played.
***
### `onBeatHit(curBeat:Int)`
This function is run every time a beat is hit in the currently loaded song. The `curBeat` variable reflects the current step in the song being played.
***
### `onDestroy()`
This function is run when your state is being destroyed. 

# Stage Scripts
## Basics
When creating your stage, refer to the [Stage File Formatting Page](https://github.com/DuskieWhy/NightmareVision/wiki/Basic-Modding#stage-file-formatting) to properly format your stage. 

## Functions
This script refers to all the basic functions that scripts use (those are listed higher up on this page) and only has one exclusive function to it. 

### `onLoad()`
This function is loaded when your stage is created. You will typically put all of the stage objects within this function.
> NOTE: This function is only run on HScript files. For LUA, it will run `onCreate`.


# Song Scripts
These scripts will run in `PlayState`. There are two locations you can put these scripts, in a `scripts` folder or in your song's folder if you want that script to run only in that song. HScript and LUA files are supported.

