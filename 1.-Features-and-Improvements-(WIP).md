While Nightmare Vision is a fork of Psych Engine 0.5.2h, the codebase has been heavily modified to expand on soft-coding and to improve performance, as well as improving upon preexisting features. There are numerous differences to Nightmare Vision that set it apart from Psych, but here are the highlights.
***
# Key Differences
## UI
| **Feature**          | Psych Engine | Nightmare Vision |
|----------------------|--------------|------------------|
| Chart Editor         |       <img width=auto height=auto alt="Psych Chart Editor" src="https://github.com/user-attachments/assets/e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" />       |    <img width=auto height=auto alt="NMV Chart Editor (indev)" src="https://github.com/user-attachments/assets/adab0fe2-e268-479c-9675-940e242c2d5c" />    |
| Character Editor     |<img width=auto height=auto alt="char psych" src="https://github.com/user-attachments/assets/f9645c53-c1e0-4772-a985-45e144ed31d7" />|<img width=auto height=auto alt="NMV Character Editor (indev)" src="https://github.com/user-attachments/assets/6fe3b86a-5e31-4d00-b088-32d2c94f14e6" />|
| Song Metadata Editor |      N/A     |<img width=auto height=auto alt="NMV Metadata Editor (indev)" src="https://github.com/user-attachments/assets/f417715b-c55f-42be-8f8a-50edb671fbcb" />|
## File Structure 
The file structure in Nightmare Vision has been reorganized to be more concise and to just make more sense (why were song charts and audio separated in the first place??)

Some notable differences are:
| Psych Engine | Nightmare Vision |
|--------------|------------------|
|<pre>YourMod<br>├── characters<br>├── custom_events<br>├── custom_notetypes<br>├── data<br>│   ├── your-song(json)<br>├── images<br>│   └── icons<br>├── scripts<br>├── songs<br>│   └── your-song(ogg)<br>└── stages<br>    └── your-stage.lua<br>    └── your-stage.json<br>└── weeks<br></pre> | <pre>YourMod<br>├── data<br>│   ├── events<br>│   ├── noteskins<br>│   ├── notetypes<br>│   └── weeks<br>├── images<br>│   └── ui<br>│       └── icons<br>├── scripts<br>│   ├── states<br>│   └── substates<br>├── songs<br>│   └── your-song<br>│       ├── audio<br>│       └── charts<br>└── stages<br>    └── your-stage</pre>|

If you want a more detailed view of NMV's file structure, please see [Basic Set-up: File Organization](https://github.com/NMVTeam/NightmareVision/wiki/Basic-Set%E2%80%90up#file-organization).

***
# Other Features and Improvements
Nightmare Vision has a myriad of other differences that set it apart from Psych Engine. To list a few:

## Improvements
* New input system (with native gamepad support)
* BetterTextureAtlas support via [flixel-animate](https://github.com/MaybeMaru/flixel-animate)
* Optimized memory usage
* Uses base game's optimized libraries
## New Features
* Scriptable objects via Hscript (including but not limited to)
  * Custom menus and HUDs
  * Characters
  * Notes and note skins
  * Stages
  * Song events
  * See [Scripting](https://github.com/NMVTeam/NightmareVision/wiki/Scripting) for more information
* Robust modcharting system
  * See [Modchart Modifiers](https://github.com/NMVTeam/NightmareVision/wiki/Modcharts----Modifiers-(WIP)) for more information

