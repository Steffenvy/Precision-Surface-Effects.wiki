Depending on maxOutputCount, you can receive more than 1 SoundType. The highest "weighted" sounds will be given priority when culling the list to the max count. 
You are also given control over the minimumWeight. Any sounds with lower weight than this are smoothly culled away, this means that even if a surface has e.g. 1% weight of dirt, it doesn't have to waste resources playing that sound (so long as the minimumWeight you set is 0.01 or larger). 

By "smoothly culled away" I mean the weights are all shifted downward, remapped from the range

`1<->minimumWeight `

to 

`1<->0 `

This means that setting a high minimumWeight will make all sounds with a weight lower than 1 quieter, depending on how close they are to the minimumWeight. You can visualize this easily with the  ArraycastTester.


"Blends" refers to a set of surfaceTypes which have individual control over their respective weights, which are internally normalized. For example you could have a Blends group of 2: 
* "Grass", weight 2, normalized weight: 0.66666
* "Stone", weight 1, normalized weight: 0.33333

And what that means is that the sounds will have 0.66666 and 0.33333 as their volumeMultipliers. If you set maxOutputCount to 1, the weights are NOT renormalized. The volume will still be 0.66666 "Grass".

Terrains have their own blending system with their alphaMaps, which works together with this Blends system; they are accumulated for each relevant splat, and then sorted and . The sampling used for Terrain's alphaMaps is bilinear.

The string references are searched for keywords that belong to the SurfaceTypes, as usual.


