Blends, Collision Effects, Particle Overrides, and Particle Sets all have control over a multiplier struct called `ParticleMultipliers`
- `float countMultiplier`
- `float sizeMultiplier`

However they are separated into 2 fields:
- `ParticleMultipliers selfParticleMultipliers`
- `ParticleMultipliers otherParticleMultipliers`

No matter where you find these fields, they all mean the same thing:

- "Self" -> The object querying/The colliding object
- "Other" -> The object being queried/The object being collided against

The difference is:
**Self is the object that is sampling the surface types of the other object.**
- Collision Effects:
   - If A has a CollisionEffects component and B doesn't, then A is "self"
   - If both have CollisionEffects, then:
      - If A has a higher priority, then A is "self"; if B has a higher priority, then B is "self"
      - If they have the same priority, then it is "random" whether A or B will be "self" within a frame (and the other object being "other")
- Footsteps
   - The object creating footsteps is "self"
- GunShooter
   - GunShooter is "self"

You _need_ to remember that "self" means the object that is testing for SurfaceTypes in the object "other", because you have the 2 multiplier fields in most of the **Markers**, and intuitively "self" feels like it should represent the object the Marker component is attached to, but it does not. 
_**"Other" is always the object being queried. "Self" is the object that is querying.**_


The object "other" needs to indicate what SurfaceType it represents; it needs a Marker or a valid Material name.


### Flipping

In ParticleSets and ParticleOverrides, you have control over the booleans: `flipSelf` and `isBoth`.
What FlipSelf does is it reverses the selfType of the SurfaceParticles prefab/s. The idea is that a SurfaceParticles prefab is designed around either the:
- The damage particles coming from "other".
- The damage particles coming from "self"
- Both

And by "damage" particles I mean shrapnel/fragments/smoke/feathers/sparks/etc.


The perspective of how you make these prefabs matters, sparks are particles created FROM a metal ball striking stone. Stone particles are created FROM the stone being striked.

But if you make one of these prefabs with the opposite perspective, the boolean `flipSelf` will reverse the perspective without you needing to create a prefab variant with an override. And the boolean `isBoth` means the particles will be created from both perspectives, this is how it should be in the case of Stone-x-Stone or Metal-x-Metal or Wood-x-Wood, etc.

Giving control over the perspective allows you to properly use assymetrical ParticleSystem shapes if you want. It also means the size and count multipliers are applied only to the particles you want.