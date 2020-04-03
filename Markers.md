Markers are used to override which SurfaceType/s a (non-Terrain) object represents.

- SurfaceBlendOverrideMarker:
This overrides the Blend of specific submeshes (by ID). You can override whichever of the submeshes you want, you don't have to override them all. If you don't override a specific submesh material, then it will attempt other methods of finding the SurfaceType/s. This requires a non-convex MeshCollider, MeshFilter, and MeshRenderer.

- SurfaceTypeMarker:
This overrides an entire object's SurfaceType in the simplest way, with no control over volume and pitch multipliers, and no blending, only one type, found using a reference string (tested if a keyword is contained within it).

- SurfaceBlendMarker:
This overrides an entire object's SurfaceType Blends.


SurfaceTypeMarker/SurfaceBlendMarker will be fallbacks in the case of a non-convex MeshCollider. This is the attempt sequence (it will stop once it has gotten results):

1. SurfaceBlendOverrideMarker
2. Non-convex submesh material names
3. SurfaceTypeMarker/SurfaceBlendMarker
4. First material name

The first 2 only apply to non-convex MeshColliders.


SurfaceTypeMarker/SurfaceBlendMarker don't need a MeshRenderer. In the case that a collider doesn't have a MeshRenderer, it is advised to use them (unless you want to default to the default SurfaceType).