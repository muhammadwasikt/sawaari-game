# Sawari Asset Production — Phase 1

## Scope
Build on the existing GDevelop 5.6 project and its current GLB assets. This phase is an asset-integration and quality pass, not a rewrite of driving, camera, touch controls, or scene logic.

## Existing asset inventory (repository audit)
The current `assets/` folder includes:
- `Karachi Taxi.glb` — existing player taxi model/livery.
- `Sedan Sports.glb`, `Orange - Sedan Sports.glb`, `Suv Luxury5.glb`, `Van2.glb` — existing vehicle meshes suitable for evaluation as traffic placeholders, subject to license/provenance review.
- `Common Tree 1.glb`, `Large Building A.glb`, `Large Building F2.glb` — existing environment meshes.
- `Road Straight.glb`, `Road Crossroad Path.glb`, `Road Intersection Path.glb` — existing road pieces.
- Skybox faces and mobile joystick images.

These names establish file presence only; geometry quality, materials, license, scale, pivots, collision, and runtime behavior still require validation.

## Phase 1 deliverable
1. Audit the current GLB assets in Blender or an equivalent GLB inspector: dimensions, forward axis, mesh/material count, texture references, triangle count, and provenance/license.
2. Preserve existing driving, camera, keyboard, and touch behavior. Do not replace the GDevelop project or modify unrelated gameplay/UI.
3. Establish one consistent vehicle/asset scale and orientation from the working player taxi. Document required corrections before changing source assets.
4. Create a focused Karachi street-block art pass using the existing road/building assets first; add only missing high-value local details (Urdu/English shop signage, kerbs, poles/wires, road markings, stalls) as separate reusable assets.
5. Prepare a traffic-asset shortlist from existing models; do not label generic models as Corolla/Mehran/Alto or Pakistani vehicles unless their silhouette is genuinely accurate.
6. Import changes into a separate test scene or isolated test branch before touching the playable scene.

## Acceptance checks
- Existing project opens in GDevelop without missing-resource warnings.
- Existing controls and vehicle/camera behavior remain unchanged.
- All added GLBs load with materials/textures intact and correct scale/orientation.
- No new asset is called production-ready until license/provenance and runtime checks are recorded.
- Compare desktop and mobile performance before merging into `main`.

## Deferred
Exact Corolla/Mehran/Alto models, animated pedestrians, moving local traffic, surveyed Saddar/Clifton OSM reconstruction, missions, and career systems remain out of this first asset pass. They should follow after the current asset baseline is inspected and the first street block is validated.

## Next action
Run the GLB audit and capture a baseline preview of the existing player taxi and street block. Use those results to decide whether to optimize/retexture existing assets or commission/create replacements.