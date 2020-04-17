<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

### Markers are used to override which SurfaceType/s a (non-Terrain) object represents.

- **SurfaceBlendOverrideMarker:**
This overrides the Blend of specific submeshes (by ID). You can override whichever of the submeshes you want, you don't have to override them all. If you don't override a specific submesh material, then it will attempt other methods of finding the SurfaceType/s. This requires a non-convex MeshCollider, MeshFilter, and MeshRenderer. Be warned that if the material count/order changes, the indexes might no longer valid (and you'll need to reassign them).

- **SurfaceBlendMapMarker:**
This uses one or more Texture's RGBA channels to blend between 4 SurfaceBlends (the container for blends), so long as the material ID is included in the blendMap. The channels are clamped/normalized above a sum of 1, so if the color sampled is (1,1,1,1) (white) then each of the BlendMap's SurfaceBlends (r, g, b, and a) will have 25% weight. You can create multiple BlendMaps if you need more than 4 blend types, and you can give them different relative weights, however, a material ID will need to exist in each of those BlendMaps for those weights to be relevant to the material ID.

- **SurfaceTypeMarker:**
This overrides an entire object's SurfaceType in the simplest way, with no control over volume and pitch multipliers, and no blending, only one type.

- **SurfaceBlendMarker:**
This overrides an entire object's SurfaceType Blends.


**SurfaceTypeMarker**/**SurfaceBlendMarker** will be fallbacks in the case of a non-convex MeshCollider. This is the attempt sequence (it will stop once it has gotten results):

1. **SurfaceBlendMapMarker**
2. **SurfaceBlendOverrideMarker**
3. Non-convex submesh materials
   - SurfaceData's materialBlendOverrides
   - Name searched for keywords
4. **SurfaceTypeMarker**/**SurfaceBlendMarker**
5. First material
   - SurfaceData's materialBlendOverrides
   - Name searched for keywords
6. Default SurfaceType

#1, #2, and #3 only apply to non-convex MeshColliders when using Raycast/Spherecast (Collisions don't know the triangleIndex so it can't find the submesh).
Only #4 and #6 apply when the GameObject doesn't have a MeshRenderer.

**SurfaceTypeMarker**/**SurfaceBlendMarker** don't need a MeshRenderer. In the case that a collider doesn't have a MeshRenderer, it is advised to use them (unless you want to default to the default SurfaceType).

If you want to use CollisionSounds.cs with the support for non-convex MeshColliders disabled, then you can use **SurfaceTypeMarker** or **SurfaceBlendMarker** to provide the default SurfaceType/s, whereas footsteps (which use Ray/SphereCasts) will still be high quality.