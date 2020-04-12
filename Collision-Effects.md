



_Warning:_ Using CollisionEffects on a fast downward rigidbody which is not 'Continuous Speculative', (and especially if the impactCooldown is higher than 0), can make the wrong sounds if a collider it will hit is too thin and close above the (for example) TerrainCollider. This happens because the discrete physics steps happen too infrequently to resolve the Collider before it reaches the TerrainCollider below (so it makes the sounds expected for colliding with the TerrainCollider, and if the cooldown is higher than 0 it can additionally prevent the proper Collider's sound from playing).


The **maxVolume** settings are essentially only to make the game more pleasant, because with massive objects the volume would hurt your ear, especially so in real life with such huge impacts, but games are meant to be fun.


_**If a lot of sounds are occurring, there can be quite a lot of popping if you don't increase your "Max Real Voices" in project settings' audio tab**_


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
`float soundSpeedMultiplier`
`float soundForceMultiplier`
`float totalVolumeMultiplier`
`float totalPitchMultiplier`
- These are used to easily scale certain aspects of the sounds, for example if you want to scale up a sphere you likely want to:
   - Scale the pitch down
   - Scale the speed down
   - Scale the force down
- Volume multiplier is almost the same as force multiplier, however the force multiplier also affects the force tested against `forceChangeToImpact`.
- These scalers apply only to sounds, not particles.

### Impact Sound
`AudioSource[] audioSources`
- You specify which audiosources you want to play sounds with. They can be all the same because it uses PlayOneShot, but that would break support for different pitchMultipliers.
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
This increases/decreases the pitch by the speed. (I would recommend decreasing for impact sounds)

### Friction Sound
`bool doFrictionSound`
- You can disable friction sounds (for performance)

This shares a lot of similar fields to the Impact Sounds, these are the differences:
`AudioSource[] audioSources`
- They can't be all the same

`float pitchBySpeed`
- It should only be a positive value for friction sounds.
- Be careful with this, because it can make the sounds feel robotic if the value is too high.

`float maxForce`
- This clamps the forces so that it doesn't get hung up on too large volumes for too long.

#### Amounts
`float rollingAmount` - `float slidingAmount`
- These multiply the rolling speed(velocity of the Rigidbody's center)/sliding speed(velocity at the contact point) respectively (afterwhich they are added together). This is then used with volumeFaderBySpeedRange to fade the volume of the friction sound.

#### Rates
`float clipChangeSmoothTime`
- This is the time in seconds that it takes to fade away a friction sound when the AudioSource is wanted for another SurfaceType

`SmoothTimes volumeSmoothTimes`
- This contains `float up` and `float down`, which are the time in seconds that the volume is smoothly interpolated, up if the target volume is higher than the current volume, down if not. I believe it is good to separate up/down control. This is especially important because the physics (FixedUpdate) interval is not the same as the default, Update.

`float pitchSmoothTime`
- This is the time in seconds to smoothly interpolate the pitch

`float frictionNormalForceMultiplier `
This multiplies the force that is along the contact normal, because friction sound generally cares most about forces perpendicular to the surface normal. 

### Vibration Sound
`AudioSource audioSource`
- The AudioSource used for the vibration sound

`bool doVibrationSound`
- You can disable the vibration sound (for performance)

`float volumeByForce`
- Scales the volume by the forces involved

`float basePitch`
- The default pitch at 0 speed

`float pitchBySpeed`
- Increases the pitch by the speeds involved

`float smoothTime`
- This is used to interpolate the pitch and volume. The reason it's needed is because the physics (FixedUpdate) interval is not the same as the default, Update. This is mostly put into effect for when the volume increases (such as on impact) because the decay rates smoothly decrease the volume.

`float maxForce`
- This is used to clamp the forces stored, this can be important if let's say an object is hit with a gajillion newtons, the decaying would take a long time to fade the volume, because although the volume would like to be ear splitting (let's say 100000 volume), it would have to be clamped to 1 or lower, so it would ring at the same volume for a very long time. 

`float maxVolume`
- To clamp the volume, to prevent massive objects from irritating the player's ears (like they would realistically, in real life).

#### (Force) Decay
`float exponentialDecay`
- The decay that doesn't regard itself with the size of the current force, it is a multiplier like this: `*= 1 / (1 + Time.deltaTime * exponentialDecay)`

`float linearDecay`
- Linearly decreases the force. This is helpful to silence the volume quickly, because the exponential decay would never reach 0, and at small values it would remain an active AudioSource (although I do check audibility based on the arbitrary constant: `0.00001`).

#### Contribution
`float frictionForceMultiplier`
`float frictionSpeedMultiplier`

`float impactForceMultiplier`
`float impactSpeedMultiplier`

- These allow you control over how much of Friction/Impact is taken into account
- Friction Sound only contributes if it's enabled

## Particles
`ParticlesType particlesType`
- Enum that allows you to decide when to create particles within `None, ImpactOnly, ImpactAndFriction`

`SurfaceParticleSet particleSet`
- Which ParticleSet to use for particles. If the SurfaceData assigned to it is not the same as the one assigned to the SurfaceSoundSet `soundSet`, it will sample the SurfaceTypes twice, which is not very performant.

`float minimumTypeWeight`
- The minimum SurfaceType weight to consider

`float selfHardness`
- Different surfaces can define the hardnesses they represent. (I would have liked to do a (proper) physically based system for PSE (but PhysX is not good enough for it), and this is a sign of my wishes for it). An impact's duration is not the same as Time.fixedDeltaTime, nor should it be 0 like PhysX attempts to resolve things to, but instead it (should) take place over a longer period of time. For example, a metal sphere hitting dirt should take a longer time to bounce than if it hit concrete. So to find my (extremely) approximated impact duration, I use this: `IMPACT_DURATION_CONSTANT / Mathf.Max(0.00000001f, particles.selfHardness * soundOutputs.hardness);`. The reason to find the impact duration is to find the peak forces involved (force = impulse / duration) to scale the particles in the SurfaceParticles script, so that bigger collisions (bigger forces) should have bigger particles.
`Color selfColor`
- This is used to color the particles if the particles are considered "self" particles

`ParticleMultipliers selfMultipliers`
- These multiply the count and size of particles that are considered "self" particles

`ParticleMultipliers otherMultipliers`
- These multiply the count and size of particles that are considered "other" particles

`float minimumParticleShapeRadius`
- This is added to the radius calculated for the ParticleSystem's Shape, so if the calculated radius is 3 and this is .3, the total radius of the shape is 3.3. The reason for that is a big sphere would likely have a larger contact area with the ground (because of deformation, which is not a concept in PhysX), and therefore the particles should be created around a larger area.

`Vector2 faderBySpeedRange`
- This fades the number of particles created depending on the speed. (the multiplier `soundSpeedMultiplier` doesn't affect it)