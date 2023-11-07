# Progression System
The Progression prefab object can be found under Game Components > Managers > Progression. This is where you will be able to tweak the game's difficulty settings.

## Creature Spawn Curves
Each creature type has its own spawn curve defined here. When you define a spawn curve, it's important to note the axes. The x-axis (horizontal) should only go up to 500 and represents each level in the game. The y-axis (vertical) should only go up to 100 and represents the percentage chance that the creature will spawn at a given level. Each creature will need a spawn curve defined or it will not spawn at runtime.

These curves are made using Animation Curves, which are native to Unity. For more information about how to edit Animation Curves, please see this [article](https://blog.unity.com/games/animation-curves-the-ultimate-design-lever) with screenshots.

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/655f148c-c181-4e77-b831-9e74ee5b5a22)

## Other Curves
You may notice that the Progression object has more curves than discussed above. These curves work much the same as the Creature Spawn curves discussed above, but they control other aspects of the game.

**Creature Count Curve** defines how many creatures will spawn in each level. This curve should have a max x-value of 500 while the other two curves have no restrictions. **Creatures Per Hoard Curve** defines the average number of creatures per hoard at any given level. **Fluctuation Threshold** defines how much the number of creatures per hoard can fluctuate while maintaining its set average. This is what keeps every hoard from having the exact same number of creatures at every level.

![image](https://github.com/ANGELB3AR/NecroWars-Mobile/assets/106122838/1f92b687-578a-4bb3-8324-7a22a489c8fb)

No matter what the curves look like, each hoard will spawn with at least one creature. Please do not touch any settings below the curves described above at this time. Future updates may yield more progressions options.