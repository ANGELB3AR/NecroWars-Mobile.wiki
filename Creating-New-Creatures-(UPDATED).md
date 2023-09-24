# Creating New Creatures
This chapter is the first step to creating a new creature for the game. Start here.

## Initial Creation
**Step 1**: Navigate to the CreatureConfigs folder located at Assets/Prefabs/Creatures/CreatureConfigs. Right-click and select Create > Create New Creature.<br><br>
**Step 2**: Rename the file the same as the Creature Name field (this is important or it won't load correctly at runtime). Fill in the rest of the available settings. Hover over the various options for a quick description. See the [Creating Creature Models](https://github.com/ANGELB3AR/NecroWars-Mobile/wiki/Creating-Creature-Models#creating-creature-models) chapter for details on how to create that component.<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/da1c63e9-bb90-4983-b028-47288859335d) <br><br>
**Step 3**: Create a new folder for the new creature in Assets/Prefabs/Creatures with the same name as the Creature Name. Organize this folder however you see fit. This is where you will store all the various components of the creature for quick reference.<br><br>

## Bonus Attack (OPTIONAL)
**Step 4**: Create a new bonus attack in your creature's folder by right-clicking and selecting Create > Create New Bonus Attack. Rename the new bonus attack whatever you like. Drag & drop the new file into the Bonus Attack Config slot on the creature.<br><br>
**Step 5**: Create a new bonus attack effect by right-clicking and selecting Create > Create New Bonus Attack Effect > [Select one of the available options]. Rename the file whatever you like. Drag & drop it into the Bonus Attack Effects slot on either the creature config file or the bonus attack file. They will update each other as you make adjustments. There is no limit on how many effects you can add to a bonus attack.<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/197ccdc5-581b-4e8e-b1d8-3d3bc507bee2)<br><br>
NOTE: Bonus attack effects must be scripted. Talk to your Developer about creating new effect types.