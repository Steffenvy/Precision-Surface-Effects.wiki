<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

These can be applied to static geometry.

You should always use a **VibrationMarker** to point to a vibration sound, otherwise if something collides it won't know if or where a VibrationSound exists. You should add the component even if you are using a **CollisionEffects**, because a higher priority **CollisionEffects** will need to know the existence of the other object's vibration sound.

## BasicVibrationSound.cs

`SoundScaling scaling`
- Scales the speeds and forces given. It is probably a good idea to use the script CEVibrationScaling.cs (Collision-Effects Vibration Scaling) to synchronize the multipliers from this component and the CollisionEffects component.

`VibrationContribution contribution`
   - `float frictionForceMultiplier` - `float frictionSpeedMultiplier` - `float impactForceMultiplier` - `float impactSpeedMultiplier`
      - These allow you control over how much of Friction/Impact is taken into account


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

