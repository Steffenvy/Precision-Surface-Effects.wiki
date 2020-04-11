



Warning: Using CollisionSounds on a fast downward rigidbody which is not 'Continuous Speculative', (and especially if the impactCooldown is higher than 0), can make the wrong sounds if a collider it will hit is too thin and close above the (for example) TerrainCollider. This happens because the discrete physics steps happen too infrequently to resolve the Collider before it reaches the TerrainCollider below (so it makes the sounds expected for colliding with the TerrainCollider, and if the cooldown is higher than 0 it can additionally prevent the proper Collider's sound from playing).


The **maxVolume** settings are essentially only to make the game more pleasant, because with massive objects the volume would hurt your ear, especially so in real life with such huge impacts, but games are meant to be fun.


If a lot of sounds are occurring, there can be quite a lot of popping if you don't increase your "Max Real Voices" in project settings' audio tab


# Script

`bool findMeshColliderSubmesh`
- If enabled, it will use a raycast to find the submesh of a non-convex MeshCollider

### Impacts

`float impactCooldown`
- This prevents multiple impacts shortly after each other


`bool doImpactByForceChange` - `float forceChangeToImpact`
- This allows an impact to be generated during OnCollisionStay if the change in forces is sudden enough. This is useful because frequently an object will tilt and fall while remaining in contact, but a sound should still be made
- This is that threshold, the change required

## Sounds
`SurfaceSoundSet soundSet`
- This is the soundSet used for the Impact and Friction sound

### Scaling
`float speedMultiplier`
`float forceMultiplier`
`float totalVolumeMultiplier`
`float totalPitchMultiplier`
- These are used to easily scale certain aspects of the sounds, for example if you want to scale up a sphere you likely want to:
   - Scale the pitch down
   - Scale the speed down
   - Scale the force down
- Volume multiplier is almost the same as force multiplier, however the force multiplier also affects the force tested against `forceChangeToImpact`.

### Impact Sound
`AudioSource[] audioSources`
- You specify which audiosources you want to play sounds with. They can be all the same (for impactSounds only) because it uses PlayOneShot, but that would break support for different pitchMultipliers.
`float minimumTypeWeight`
- The minimum SurfaceType weight to consider

#### Volume
`float volumeByForce`
- How much force (multiplied by forceMultiplier btw) for how much volume

`Vector2 volumeFaderBySpeedRange `
- The range of speed that fades the sounds. Any speed at or lower than the `x` value multiplies the volume by 0, any speed higher or equal to the `y` value multiplies the volume by 1.

`float maxVolume`
- To clamp the volume, to prevent massive objects from irritating the player's ears (like they would realistically, in real life).

#### Pitch
`float basePitch`
The default pitch at 0 speed

`float pitchBySpeed`
This increases the pitch by the speed. Be careful with this though, because it can make the sounds feel robotic if the value is too high, and in that case it might even be best to not increase the pitch at all.

 