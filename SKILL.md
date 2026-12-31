---
name: speed-webgl
description: Use for SPEED racing game changes, especially vehicle meshes, clearcoat paint, HDRI lighting, color grading, ambient occlusion, heat haze distortion, planar reflections, audio, mobile controls, gameplay and WebGL performance testing.
---

# SPEED racing game

Locate outputs/Speed.html and check whether work/publish/index.html matches before editing. Preserve embedded data scripts. Read targeted lines to avoid large encoded assets.

## Rendering

Inspect vehicleMesh, finishPanels and litPanel. Use paintPanels only for bodywork and reset it after each section. Check glassPaint for windows. Keep brake lights and wheel details separate. Smooth shared normals only across shallow creases.
Use linear radiance for the HDR environment. Decode RGBM before lighting, distinguish diffuse irradiance from specular reflection, attenuate base paint under the dielectric coat using Fresnel and compress highlights before display. Keep texture units distinct and restore active texture zero. Check dark, white and saturated cars in both camera directions. Retain offline operation and WebGL 1 compatibility.

## Planar reflections

- Use planarRoad for wet asphalt, the studio and the Drift Arena pad. Tag the receiving asphalt with materialOffset 2, then reset the offset. Mirror above-plane geometry about y = 0. Exclude the floor and below-plane fragments from the reflection pass.
- Bind planarDummy on unit 6 while writing planarTex. Check framebuffer completeness, restore the viewport and vertex attributes, and bind the reflection for the main pass before bloom reuses the texture unit. Keep the scaled target capped at 960 pixels on the longest edge.
- Project with gl_FragCoord divided by planarScreen. Keep roughness and puddles fixed in arena coordinates through turns. Blend by alpha, grazing angle, surface wetness and distance. Fade out on grades and keep a fallback when the framebuffer is unavailable.
- Test dry and wet drifts, mobile resize, studio, cockpit and track transitions. Check WebGL errors and frame time. Screen-space sparks and HUD elements are composited after the reflection pass.

## Heat haze distortion

- Use the existing screenProgram scene texture before bloom and color grading. Offset sampling coordinates in aspect-correct units and clamp at the viewport edges. Keep the HUD and touch controls outside this pass.
- Project each model's exhaust outlets through the chase camera. Account for steering, vehicle scale, suspension lift, single outlets and twin jets. Drive turbulence from RPM, throttle, boost and overrun with a fast rise and gradual cooldown. Reset on car changes. Keep exhaust heat off in electric mode, the garage, alternate cameras and reduced motion.
- Limit noise calculations to the plume. Keep road shimmer near the horizon on dry roads, strongest in the desert. Check stationary revs, lift-off, boost, rain and mobile portrait. Watch for warped taillights, screen-edge streaking and frame time regressions.

## Color grading

- Trace the color space of each pass first. Balance exposure and white balance in linear light before tone mapping. Apply a subtle contrast curve and adjust saturation around luminance. Encode for display once.
- Check both screenProgram paths, including onlyGlow, and the direct render path when post-processing is disabled. Apply the final grade once per frame. Keep HUD colors, depth data and reflection captures outside the display grade.
- Compare the same camera and weather with the grade enabled and bypassed. Check for clipped highlights on the white Miata, lost details in black paint, and shifts in red brake lights or green Bilson stripes. Repeat with bloom on and off.

## Ambient occlusion

- Inspect part.ao and rawAO before adding shading. Preserve per-vertex values through mesh splits and wheel animation. Treat missing samples as fully lit. Check whether vertex colors already include occlusion before multiplying again.
- For procedural cars, use short, smooth contact gradients inside wheel arches, grille recesses and panel seams. Apply occlusion to indirect diffuse light. Preserve direct light, emissive lamps and clearcoat reflections. Keep tire contact shadows aligned with the ground during suspension travel and wheelies.
- Prefer baked or analytic occlusion on mobile. If adding screen-space occlusion, verify depth availability, reject sky and large depth discontinuities, and use a depth-aware blur. Provide a fallback for WebGL 1 devices without depth textures.
- Inspect moving wheels, the Miata pop-ups and the studio floor from both camera directions. Compare before and after at the same exposure. Check for dark outlines, flicker and doubled contact shadows. Measure frame time on mobile before enabling an extra pass.

## Gameplay

Check model IDs against garage buttons, drag selectors, arcadeMph and powerSounds. Keep physics in metres per second and apply display conversion once. Integrate keyboard and touch controls with race, pause, reset and garage transitions. Exercise throttle, braking, shifting and power-mode changes. Check model-specific controls for conflicts.

## Verification

Parse the main inline script and test a temporary copy in Chrome. In the game script context select every model in menu state, draw a frame and check gl.getError(). Check coatSize and count against their buffers. Inspect screenshots at landscape and phone sizes. Test a launch and restart. Keep test code out of shipped HTML. For authorized publication compare the live page to the tested source, normalizing line endings.

## Clearcoat paint and HDRI lighting in SPEED

- Trace panel normals from `litPanel` through `finishPanels` to the fragment shader. Keep paint normals at unit length and glass normals at length two. The shader uses the squared length to identify glass.
- In `buildRadiance`, generate the 512 by 256 cylindrical equal-area panorama once. Keep its RGBM range of 20 synchronized with `radiance`. Bind `radianceMap` to texture unit 5, generate mipmaps and restore `gl.TEXTURE0`. Check for sampler conflicts before adding another texture.
- Use the normal for broad ambient lighting and the reflected view direction for clearcoat highlights. The current mip bias approximates roughness. Preserve the live environment cube for nearby scenery. Avoid applying sky tint twice.
- Keep the base pigment, metallic flakes and clearcoat separate. Check reflections at grazing angles. Apply highlight compression before display conversion. Check the white Roadster for lost contours and the dark Bilson for crushed shadows. Keep the Bilson's green stripes and the Roadster's headlights readable.
- When changing the sun or sky, compare the visible sky, reflected horizon, road highlights and shadow direction. Test with reflections enabled and disabled. Keep the procedural panorama available offline.

## Regression and release checks

Use the installed Playwright skills when browser automation is useful. Test the garage, front and rear cameras, cockpit, a moving race and touch controls. Verify a Roadster takeoff, obstacle clearance and landing. Check that the Bilson V18 goes silent in electric mode and that Autopilot stays engaged across mode changes. Compare frame time with the previous build before increasing shader cost.

For an authorized release, compare the tested game with the staged index, review the diff and confirm the intended remote and branch. Check the remote commit after pushing and verify the deployed page separately. If approval review blocks a push, keep the local commit, report the blocker and leave the release marked unpublished.
