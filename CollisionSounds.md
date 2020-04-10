



Warning: Using CollisionSounds on a fast downward rigidbody which is not 'Continuous Speculative', (and especially if the impactCooldown is higher than 0), can make the wrong sounds if a collider it will hit is too thin and close above the (for example) TerrainCollider. This happens because the discrete physics steps happen too infrequently to resolve the Collider before it reaches the TerrainCollider below (so it makes the sounds expected for colliding with the TerrainCollider, and if the cooldown is higher than 0 it can additionally prevent the proper Collider's sound from playing).