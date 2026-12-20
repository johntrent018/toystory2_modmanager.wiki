![Banner of the project depicting the project's logo in the Toy Story 2 style in front of Andy's bedroom wallpaper (white clouds on skyblue background) from the movies](assets/ts2_modmanager_githubbanner.webp)

This document lists planned releases and their content. There are no release dates. I publish a release when it is ready.
This list can change at any time, but the main project goal stays the same. Thank you for using the Mod Manager.

<a href="https://github.com/johntrent018/toystory2_modmanager/releases">
  <img src="https://img.shields.io/badge/Latest release-1.6.1-darkgreen" height="25" alt="Latest release">
</a>

<img src="https://img.shields.io/badge/Next release date-When it's ready-purple" height="25" alt="Release date">

## 1.7.0

* Add sound effects (SFX) to the editable resources.
	* The system detects the language of character lines and shows the correct translated text.
* Reorganize the music sub-tab to match the SFX section.
* Add an audio player to the music sub-tab.
* Add in-game text to the editable resources.
* Add these screens to the screens sub-tab:
	* Title screen
	* Main menu
	* Marketing warning
	* ESRB warning
	* Save screen (Slinky Dog)
	* Level exit screen (Hamm)
	* Game Over
	* Credits
* Simplify the help and tutorial tab.

## 1.8.0

* Add full support for partial changes to level NGN files (textures only).
  * This keeps mod archives smaller because they include only the changed parts.
  * This helps mods that change many levels.
* Add a conflict manager so users can enable multiple mods at the same time.
* Add support for area portals and shape links data in level NGN files.


## 2.0.0

* Redesign the user interface with CustomTkinter.
* Add support for multiple game instances and asset instances.
  * Users can edit NGN files that are not in the same folder as the game executable.
* Add support for the last NGN file (the level selection screen).
* Add a Lenny Editor to edit the movie viewer more easily.
* Add a Credits Editor to edit the credits more easily.

## 2.1.0

* Add sub-mods so one mod can contain multiple variants (for example, "Blue Buzz", "Yellow Buzz", and "Red Buzz").
* Detect which sub-mods can run at the same time.
* Allow mod creators to block multiple sub-mods from running at the same time.

## 2.2.0

* Add support for logic data files (.dat, .raw, and .bin).
* Add support for character 3D models and their animations (planned goal).

## 2.3.0

* Add support for level 3D models (geometries).
