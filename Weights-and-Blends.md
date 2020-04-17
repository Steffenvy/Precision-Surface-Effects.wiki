<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

Depending on "maxOutputCount", you can receive more than 1 SoundType. The highest weighted sounds will be given priority when culling the list to the max count. 
You are also given control over the minimumWeight. Any sounds with lower weight than this are smoothly culled away, this means that even if a surface has e.g. 1% weight of dirt, it doesn't have to waste resources playing that sound (so long as the minimumWeight you set is 0.01 or larger). 

"Blends" refers to a set of surfaceTypes which have individual control over their respective weights, which are internally normalized. For example you could have a Blends group of 2: 
* "Grass", weight 2, normalized weight: 0.66666
* "Stone", weight 1, normalized weight: 0.33333

And what that means is that the sounds will have 0.66666 and 0.33333 as their volumeMultipliers. If you set maxOutputCount to 1, the weights are NOT renormalized. The volume will still be 0.66666 "Grass".


The string references are searched for keywords that belong to the SurfaceTypes, as usual.

It is not a good idea to use 50%/50% weighting if you plan to frequently use maxOutputCount=1

I would recommend using 2, maybe 3 maxOutputCount. For CollisionSounds.cs this count is set by the number of AudioSources you give "impactSounds" and "frictionSounds". You could provide the same "impactSounds" AudioSource multiple times (because it uses PlayOneShot), however the pitches will all be the same, which breaks the support for different Clip pitchMultipliers.


### Gradiented Blending
Terrains have their own splat blending system with their alphaMaps, which works together with this Blends system; they are accumulated for each relevant splat, and then sorted and culled. The sampling used for Terrain's alphaMaps is bilinear, and you can see that in action using the Arraycast Tester prefab.

The component SurfaceBlendMapMarker allows similar functionality for non-convex MeshColliders, although I don't give support for generating the Texture/s, which should ideally be normalized and complete (the sum of all the BlendMaps' channels equaling 1).