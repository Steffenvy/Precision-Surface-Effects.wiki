You can override the particles for a ParticleSet in a Blend by using a ParticleOverrides asset. 

SurfaceParticles has the ability to call children SurfaceParticles prefabs, so that you can for example mix in some dusty particles along with fragment particles. A children SurfaceParticles doesn't call it's own children, this is essentially just to prevent the possibility of infinite loops.

