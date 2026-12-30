---
name: farmandeh-automotive-blender
description: Build or edit the FARMANDEH sedan in Blender (bpy). Use for body surfacing, cabin, renders and export of this project.
---
# Workflow
1. `python scripts/build_body.py` (bpy 4.5; it also runs build_interior.py) writes project/FARMANDEH_MASTER.blend.
2. `python scripts/render.py W H SAMPLES CAM_...` renders. `python scripts/export_glb.py` writes GLB and FBX.
3. Edit the scripts, not the .blend, or the next build overwrites manual changes.

# Methods that worked
- Body: loft of cross-sections driven by monotone cubic profiles (roof ZC, width W, belt ZT). Change shape there.
- Haunches, door waist and hood valley are gaussian offsets inside body_half().
- Nose/tail roundness: warp() after densifying meshes; anything added near the ends must be created before it.
- No cube primitives in the cabin: superellipsoid forms (rbox) and pad() for seats with geometric quilting.
- Door trim is parented to DOOR_* objects so it swings with the doors.
- Always render and look: recessed lights, floating mirrors and parts poking through the roof were only visible in renders.
- Glass needs lower fresnel for cabin cameras than for exterior cameras.
