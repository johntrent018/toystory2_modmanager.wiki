This is the list of all planned releases and their content to come in the future. No date available, it'll be out when it'll be ready.
This list may change any time so don't take it for absolute granted even tough the main direction of the project stays the same.

## 1.7.0

* Added SFX to the editable resources (with language recognition of characters' lines to display the associated localized text);
* Reorganized the music sub-tab to match the SFX section and integrated an audio player;
* Added in-game text to the editable resources;
* Added the following screens to the screens sub-tab:
  * title screen
  * main menu
  * marketing warning
  * esrb warning
  * save screen (Slinky Dog)
  * level exit screen (Hamm)
  * Game Over
  * Credits
* Simplified the help and tutorial tab;

## 1.8.0

* Full support for partial modification of levels NGN files, allowing mod archives to be kept smaller by including only the modified portions of those files (currently limited to textures). This is particularly useful for mods that need to make changes to a large number of in-game levels;
* Linked to the previous point : implementation of a conflict manager to allow multiple mods to be enabled at the same times;
* Support for the area portals + shape links data inside the levels NGN files;

## 2.0.0

* Complete visual overhaul using CustomTkinter;
* Support of multiple game instances and assets instances to be able for example (for those who wish it) to work on NGN files that aren't on the same folder as the game's executable;
* Support for the remaining NGN file : the level selection screen;
* Special Lenny Editor and Credits editor features to modify respectively the movie viewer and credits easier;

## 2.1.0

* Implementation of sub-mods : one mod will be able to contain multiple variants : this will allow to gather under one mod multiple mods, especially useful for mods like "Blue Buzz", "Yellow Buzz", "Red Buzz", etc... to be gathered together under one single mod. The system will also automatically detect which sub-mods can be enabled together but as a mod creator you'll be able to not allow multiple sub-mods to be enabled at the same time.

## 2.2.0

* Support for the logic data files (.dat, .raw, .bin) ;
* Support for characters 3D models with their animations (I really hope) ;

## 2.3.0

* Support for the levels 3D models (geometries).

