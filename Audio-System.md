# Audio System
The Audio System is compiled of several pieces, each of which can be tweaked in some way. Below is a description of each piece and how it can be edited for the final game.

**NOTE**: It is **NOT** necessary to duplicate audio assets before adding them to the game. This goes for ALL audio assets.

## Music
Each scene contains a `BackgroundMusic` prefab object that is already set to play a specific soundset; one for the menu and one for the game. To edit the song that plays, navigate to Game Components > Audio > Background Music Soundsets. You will find 2 soundsets named Game and Menu. To change the song, simply swap out the clip that is defined. If you add multiple clips it should loop through them all in order before starting back at the top.

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/94eb58dc-022b-4d74-9999-0f329cc84976)

## Sound Effects
Sound effects can now be added to each creature's normal attack and bonus attack! Simply navigate to that creature's configuration under Game Components > Creatures > Creature Configs and select the desired creature. There is now a slot to drag & drop a soundset for that attack's SFX.

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/ff7fbf6a-5335-4dc8-9779-6fb89ee4942c)

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/de3973fa-6684-4a62-b308-02567752b30a)

To create a soundset, right-click > Create > SimpleSoundSystem > Soundset. Name it whatever makes sense and store it within the appropriate creature's folders under Game Components > Creatures > Creature Types. Add at least one clip to the soundset. You can add as many as you like and the creature will loop through them so it adds more variety to the attack audio.

In the settings of the soundset object, please select the following:

Mixer Group: Combat (Master)

Volume Identifier: SFX (text field)

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/3e1e9c65-af81-44e4-aac2-b68be6045303)

## UI
Coming soon

## Mixer Groups
Coming soon