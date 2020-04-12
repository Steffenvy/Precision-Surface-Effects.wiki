Blends, Collision Effects, Particle Overrides, and Particle Sets all have control over a multiplier struct called `ParticleMultipliers`
- `float countMultiplier`
- `float sizeMultiplier`

However they are separated into 2 fields:
- `ParticleMultipliers selfParticleMultipliers`
- `ParticleMultipliers otherParticleMultipliers`

No matter where you find these fields, they all mean the same thing:

- "Self" -> The object querying (The colliding object)
- "Other" -> The object being queried (The object being collided against)

The difference between which is which is:
**Self is the object that is sampling the surface types of the other object. **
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


The object "other" needs to be able to be tested for what SurfaceType it represents, which means it needs a Marker or a valid Material name.