# Creating Creature Models
This chapter will help Designers to create a functional model component for a new creature. Once complete, you will be able to drag & drop the new model prefab into the Model slot on the Creature Config file.

## Model & Animation Setup
**Step 1**: Create a new folder in Assets/Prefabs/Creatures and name it the name of the new creature (i.e. "Dragon"). You will store all new prefabs for your creature in this folder. Use subfolders as needed to keep assets organized. <br><br>
**Step 2**: Look through the available asset packs and select one to be the visual model of the new creature. Convert the model to an original prefab and move it to the creature folder. You can customize the look of the model as you see fit once it has been converted to an original prefab.<br><br>
### Preparing the Model
**Step 3**: Enter the model prefab and make the following changes. Remove ALL Collider components from the game object as well as its children.<br><br>
**Step 4**: Navigate to the parent object of the model and remove all components except the Animator<br><br>
**Step 5**: Add a component called Animation Event Receiver<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/7b1291dd-fdb0-4f2f-a4f7-1d701021919d)<br>
### Preparing the Animations
**Step 6**: Inside the creature folder, create an Animation Override Controller. Name it "CreatureName_OverrideController" and replace "CreatureName" with the name of your creature.<br><br>
**Step 7**: Navigate to the Base Creature folder located at Assets/Prefabs/Creatures/Base Creature. Find the Animation Controller named 

Creature_AnimController. Drag this into the Controller slot on the new Animation Override Controller you created in Step 6.<br><br>
**Step 8**: Look through the available asset packs and select an animation for each slot in the Override column<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/3c23ab5f-8598-43c4-a7b4-f6b2876c295b)<br>
**<u>IMPORTANT INFORMATION</u>**<br>
Create a duplicate of each animation you use for a creature (ctrl + D) and store the creature's copy inside its folder. Use subfolders as needed to stay organized. If the creature will not have a bonus attack, leave the BonusAttack animation slot empty. The base animations are based on the Grunt creature and those animations can be reused by leaving the corresponding animation slot empty.<br>
### Preparing the Attack Animation
The way creatures are programmed requires a special method to be fired at the anticipated moment of impact on a creature's normal attack. You do NOT need to do this for bonus attacks as they are executed differently.<br><br>
**Step 9**: Preview the creature's copy of its normal attack animation. Find the anticipated point of impact in the animation sequence and place the scrubber line in that place in the Animation window.<br><br>
**Step 10**: Click the Add Event button 
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/5cae6d27-82cd-43f0-be8d-d14b549db258) to add an event to that keyframe in the animation.<br><br>
**Step 11**: In the inspector, click the Function dropdown and select AnimationEventReceiver > Methods > InvokeAttackAnimationEvent()<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/4a618935-5f6a-4fc6-bff7-6357738ee9ac)
