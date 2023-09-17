# Creating New Creatures

This chapter outlines the steps required for the Game Designer to create new creatures to be added to the game.

## Initial Creation
**Step 1**: Navigate to the creature prefabs located at Assets/Prefabs/Creatures/0 - Prefabs. Create a prefab variant of the prefab named "Creature".<br><br>
**Step 2**: Rename the new prefab variant "Creature_" + the name of the new creature (i.e. "Creature_Dragon")<br><br>
**Step 3**: Navigate to the creature scripts located at Assets/Scripts/CreatureTypes. Create a new C# script and give it the name of the new creature (i.e. "Dragon")<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/687c6761-0a25-44d0-81d2-05e8a7806126)<br><br>

**Step 4**: Open the new script. Delete the word "MonoBehaviour" and replace it with the word "Creature". Save and close the script.<br><br>
**Step 5**: Navigate back to the new creature prefab. Drag and drop the new creature script onto the prefab object. For organizational purpose, please ensure the script is at the top of the inspector, just underneath the Transform component.<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/321752fe-4dd1-43d7-b9ec-d7227d60b455)<br>
**Step 6**: Ensure the Components section is fully completed on every creature. Hover over the slots and a tooltip will assist you.<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/6adc16ee-78ef-4e69-9914-2cdf73b9aa14)<br>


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
**Step 7**: Navigate to the Base Creature folder located at Assets/Prefabs/Creatures/Base Creature. Find the Animation Controller named Creature_AnimController. Drag this into the Controller slot on the new Animation Override Controller you created in Step 6.<br><br>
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

## Finalizing the Prefab
**Step 1**: Navigate to the creature prefab and double-click to enter the prefab<br><br>
**Step 2**: Drag and drop the creature model prefab onto the prefab hierarchy<br><br>
![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/2d7788f8-4035-49d6-ac4f-02a5c4c0639b)<br>
**Step 3**: Adjust the scale of the model to relatively fit within the existing capsule collider component already on the prefab. This is the creature's hitbox.<br>
**DONE!**<br><br>
The creature is now available as a prefab to be put into the game. Customize the options on the custom creature component you created in Step 3 and the Health component. Talk to your Game Developer about adding custom bonus attacks and other customization options to your creature. There are a few more steps to actually making the creature available inside the game. Please see the Adding Newly Created Creatures chapter for more information.


