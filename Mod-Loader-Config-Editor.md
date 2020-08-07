## Mod Loader Config Editor

![Mod Loader Config Editor](https://github.com/igorseabra4/HeroesPowerPlant/wiki/images/HPP_modloaderconfig.png)

Use this tool to create a new or open an existing Stage.json configuration file for the Reloaded II Stage Injector. Press F2 or open it from the Editors menu.

* Use the _Level Flag_ box to choose the level this file will replace. This is important as some objects will only work in the level slots they originally belonged to (such as frogs) and pinball table and bingo slide collision also only works in slots which originally had them.
* You can set start, ending (victory animation) and bragging (for the start of multiplayer levels) positions for each team here.
  * _View Here_ will move HPP's view to the location of the entry.
  * _Drop_ causes the entry to fall to the floor.
  * _C-Drop_ places the entry in front of HPP's view, wherever it is at the moment.
* Use the value sliders to position the entry more precisely.
* For Start Positions, the _Hold Time_ value refers to the time you spend running before you gain control of the characters, in case the start _Mode_ is _Running_. 

Save your Stage.json file to the proper location once you're done editing.

* You can also open Config.cc files (legacy files from a previous Stage Injector), but not save them.
* From this dialog, you can also open the [Spline Editor](Spline-Editor-(Heroes)), Ranking Requirements Editor and EXE Extractor.

## Ranking Requirements Editor
The Ranking Requirements Editor is the planned tool to edit score ranking requirements (minimum points for A, B, C, D, E ranks). It is not yet functional.

## EXE Extractor
![EXE Extractor](https://github.com/igorseabra4/HeroesPowerPlant/wiki/images/HPP_exeextractor.png)

Use the EXE Extractor to get Start Positions (incl. End and Brag) and Splines from the Tsonic_win.exe file. Start Positions will be overwritten, Splines will be added to the end of the list without deleting existing ones.