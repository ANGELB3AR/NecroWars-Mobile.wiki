# Progression System
The Progression prefab object can be found under Game Components > Managers > Progression. This is where you will be able to tweak the game's difficulty settings.

## Creature Spawn Curves
Each creature type has its own spawn curve defined here. When you define a spawn curve, it's important to note the axes. The x-axis (horizontal) should only go up to 500 and represents each level in the game. The y-axis (vertical) should only go up to 100 and represents the percentage chance that the creature will spawn at a given level. Each creature will need a spawn curve defined or it will not spawn at runtime.

These curves are made using Animation Curves, which are native to Unity. For more information about how to edit Animation Curves, please see this [article](https://blog.unity.com/games/animation-curves-the-ultimate-design-lever) with screenshots.

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/655f148c-c181-4e77-b831-9e74ee5b5a22)

