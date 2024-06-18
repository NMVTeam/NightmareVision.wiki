# Syntax 

The syntax of HScript follows the same as the source code, `HaxeFlixel`. Any and all questions of the language itself's syntax can be found on <https://api.haxeflixel.com>.


# Basic Functions

Below are some basic functions used in most scripts, how they work, when they run, etc.

**`onCreate`**

> This function is run on the creation of the state.

**`onCreatePost`**

> This function is run after `super.create()` is called.

**`update(elapsed)` or `onUpdate(elapsed)`**

> This function is run every frame.

> This function contains the variable `elapsed` which represents the amount of milliseconds that have passed.

**`onUpdatePost(elapsed)`**

> This function is run after `super.update(elapsed)` is called.

> This function also contains the variable `elapsed` which functions the same as `update`.

**`onKeyPressed(key)`**

> This function is run every time a key is pressed.

> This function has the variable `key` which is the Integer value for the pressed key.

**`onKeyRelease(key)`**

> This function is run every time a key is released.

> This function has the variable `key` which is the Integer value for the pressed key.

**`onDestroy()`**

> This function is run when the state is destroyed.
