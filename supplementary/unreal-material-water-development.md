---
title: "Developing a Water Material in Eight Stages"
module-code: "COMP I8015"
module-title: "3D Game Development"
programme: "BSc (Hons) in Computing in Games Development"
stage: 4
institution: "DkIT"
author: "Niall McGuinness"
academic-year: "2026-27"
last-updated: "2026-12-04"
doc-type: supplementary
topic_code: MAT-S4
difficulty_tier: intermediate
duration: "Self-study, about 60 min reading plus 30 min worked example"
prerequisites: [01_pbr_and_material_editor, 06_geometry_and_scene_aware_materials]
feeds_into: [07_composite_effects, lab_11_water_and_hologram]
engine_version: "UE 5.7"
---

# Developing a Water Material in Eight Stages

---

## 1. Key Concepts

1. **Build a composite effect one layer at a time.** Each stage of this water adds one idea, so when something breaks you know which layer caused it.
2. **Depth drives almost everything.** `SceneDepth - PixelDepth` gives the thickness of water under each pixel. Colour, opacity, foam and shore lines all read it.
3. **A noisy threshold breaks up a clean band.** Moving the foam border in and out with world-space noise hides the fact that it follows a depth contour.
4. **Lighting a translucent surface is expensive.** Switching from `Unlit` to lit `Surface ForwardShading` multiplies the pixel instruction count by about five.
5. **Two panning normals hide the repeat.** Two copies of one normal map, at different sizes and directions, never line up the same way twice.
6. **Absorption is exponential, per colour.** Real water removes red light first, so a Beer-Lambert falloff gives the shift from clear to cyan to blue for free.
7. **Vertex motion must bend the normal too.** A swell made with World Position Offset only looks right if its slope is added to the normal.
8. **Prototype procedurally, ship baked.** Swapping the `Noise` node for two texture samples saves more instructions than the shore lines cost.

---

## 2. Framing Question

> A single depth-tinted plane already reads as "water" from far away. What does each extra layer add, and what does it cost, before the water holds up close to the camera?

---

## 3. What You Will Learn

| You will be able to | Stage |
|:---|:---|
| Measure water thickness from scene depth and use it to drive colour and opacity | 1 |
| Build a foam edge with a noisy, animated border and a falloff from the shore | 2 |
| Light a translucent surface and use Fresnel to make it more opaque at grazing angles | 3 |
| Blend two world-space panning normal maps with a whiteout blend | 4 |
| Add index-of-refraction refraction and explain where its cost appears | 5 |
| Replace a linear colour ramp with per-channel Beer-Lambert absorption | 6 |
| Displace a dense plane with two sine waves and derive the matching normal | 7 |
| Replace the `Noise` node with baked noise and add travelling shore lines | 8 |

---

## 4. Why This Matters

Water appears in almost every outdoor game, and it is the standard example of a **composite effect**: one material made of several simple techniques layered together. Notes 07 builds a water material in one demo. This document slows that down into eight saved stages, so you can open any stage, compare it with the one before, and see exactly what each layer changes on screen and in the shader cost.

The order of the stages is also the order you would build water in production. Each stage is usable on its own. If a platform cannot afford stage 3, stage 2 is still a reasonable water.

---

## 5. Core Ideas

### 5.1 How the Stages Fit Together

Every stage is a complete material that contains everything from the stages before it. The assets are in `/Game/GD/Shared/Supplementary/Water`:

| Asset | Folder | Purpose |
|:---|:---|:---|
| `MM_Env_Water01DepthColour_Trans` to `MM_Env_Water08ShoreFoam_Trans` | `Materials` | The eight stages |
| `SM_Water_Plane` | `Meshes` | A densely subdivided plane, needed for the swell in stage 7 |
| `Lvl_WaterStages` | `Levels` | A hilly terrain sitting in the water. Every screenshot below is taken from this level |

Each material groups its parameters by stage (`01 Depth Colour` to `08 Shoreline Foam`). Each parameter has a description, which you see when you hover over it in a Material Instance. Each part of the graph sits in a comment box with the stage number in its title, so you can find the nodes a stage added.

**How to read the graphs.** Data flows left to right and ends at the main material node. Each section of the graph sits in its own comment box, with the stage that added it in the title. A value that several sections need, such as the water depth, is computed once and passed between sections through a **named reroute**. A `Named Reroute Declaration` node, which has a coloured name tag, takes the value in. Each matching `Named Reroute Usage` node gives the same value back wherever it is needed, without a wire crossing the graph. To make your own, right-click in the graph and search for `Add Named Reroute Node`. The water materials use these reroutes:

| Reroute | Holds | Declared in |
|:---|:---|:---|
| `WaterDepth` | `SceneDepth - PixelDepth`, in cm | 1 - Water depth |
| `FoamNoise` | The edge noise, 0 to 1 | 2 - Edge noise (8 - Baked edge noise in stage 8) |
| `Foam` | The final foam amount, 0 to 1 | 2 - Foam edge (8 - Shoreline foam lines in stage 8) |
| `FoamEdge` | The foam edge before the shore lines are added (stage 8 only) | 2 - Foam edge |
| `WaterColour` | The water colour before foam | 1 - Depth colour (6 - Absorption from stage 6) |
| `WaterOpacity` | The water opacity before Fresnel and foam | 1 - Depth colour (6 - Absorption from stage 6) |
| `FresnelOpacity` | `Fresnel * FresnelOpacity` | 3 - Lighting and Fresnel |
| `RippleNormal` | The blended ripple normal (stages 7 and 8) | 4 - Ripples |

Stage 1 is small enough to wire straight to the outputs. From stage 2 on, a **Combine** section next to the material node lays the foam over the water colour and builds the final opacity. Each section that uses `Time` or `Absolute World Position` has its own copy of that node, which keeps the wires short and costs nothing, because the compiler merges identical nodes.

<!-- VERIFY: the right-click menu entry for named reroutes in UE 5.7 is "Add Named Reroute Node" -->

```mermaid
flowchart LR
    accTitle: Water material development stages
    accDescr: Eight stages in order. Depth colour, foam edge, lit Fresnel, ripples, refraction, absorption, swell and shore foam. Each stage adds one layer to the previous stage.
    S1[1 Depth colour] --> S2[2 Foam edge]
    S2 --> S3[3 Lit and Fresnel]
    S3 --> S4[4 Ripples]
    S4 --> S5[5 Refraction]
    S5 --> S6[6 Absorption]
    S6 --> S7[7 Swell]
    S7 --> S8[8 Shore foam and baked noise]
```

To see a stage, select the `Water` actor in `Lvl_WaterStages` and drag a stage material onto it. The water updates straight away.

The table gives the cost of each stage, read from the **Stats** panel of the Material Editor.

<!-- VERIFY: instruction counts were measured in a newer editor build. Re-read the Stats panel for each stage in UE 5.7 and update the table. -->

| Stage | Shading | Pixel shader instructions | Vertex shader instructions |
|:---|:---|:---|:---|
| 1 | Unlit | 179 | 337 |
| 2 | Unlit | 285 | 337 |
| 3 | Lit | 1466 | 337 |
| 4 | Lit | 1500 | 337 |
| 5 | Lit | 1500 | 337 |
| 6 | Lit | 1504 | 337 |
| 7 | Lit | 1537 | 377 |
| 8 | Lit | 1482 | 377 |

The vertex count only rises at stage 7, the first stage that moves vertices. Two pixel numbers stand out. Stage 3 is five times the cost of stage 2, which is the price of lighting a translucent surface. Stage 8 is cheaper than stage 7 even though it adds shore lines, because it removes the `Noise` node.

### 5.2 Stage 1 - Depth Colour and Opacity

<!-- Unreal screenshot of MM_Env_Water01DepthColour_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_01_depth_colour.png" alt="Flat unlit water around a hilly island. It is pale turquoise and clear at the shore and dark navy over deep water" width="700">

**Material:** `MM_Env_Water01DepthColour_Trans`. **Blend Mode** `Translucent`, **Shading Model** `Unlit`.

The water surface knows nothing about the ground under it, but the depth buffer does. `SceneDepth` returns the distance from the camera to the opaque scene behind the pixel, and `PixelDepth` returns the distance to the water surface itself. Their difference is the **water depth** along the view ray, in cm. It is 0 at the shoreline and grows as the floor drops away. Notes 06 section 5.8 explains both nodes.

Divide that depth by `DepthRange` and saturate it, and you get a value that goes from 0 at the shore to 1 at `DepthRange` cm deep. That one value drives both the colour and the opacity, so shallow water is light and clear and deep water is dark and solid.

The material must be `Translucent`, because only translucent materials can read `SceneDepth`. An opaque surface is itself in the depth buffer, so it would only ever see itself.

**Graph:**

<!-- Unreal Material Editor screenshot of the complete MM_Env_Water01DepthColour_Trans graph at 1:1 zoom -->
<a href="../assets/images/water/water_graph_01_depth_colour.png"><img src="../assets/images/water/water_graph_01_depth_colour.png" alt="Complete stage 1 material graph. The Water depth section subtracts PixelDepth from Scene Depth into the WaterDepth reroute. The Depth colour and opacity section divides WaterDepth by DepthRange, saturates it, lerps ShallowColour to DeepColour into Emissive Color and multiplies by MaxOpacity into Opacity" width="900"></a>

Select the image to open it at full size.

1. `SceneDepth -> Subtract.A`, `PixelDepth -> Subtract.B`. This is the water depth.
2. `Subtract -> Divide.A`, `DepthRange -> Divide.B`, `Divide -> Saturate`.
3. `ShallowColour -> Lerp.A`, `DeepColour -> Lerp.B`, `Saturate -> Lerp.Alpha`, `Lerp -> Emissive Color`.
4. `Saturate -> Multiply.A`, `MaxOpacity -> Multiply.B`, `Multiply -> Opacity`.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `DepthRange` | 01 Depth Colour | 200 | Depth in cm at which the colour reaches `DeepColour` and the opacity reaches `MaxOpacity` |
| `ShallowColour` | 01 Depth Colour | (0.1, 0.6, 0.6) | Colour where the floor is just below the surface |
| `DeepColour` | 01 Depth Colour | (0.01, 0.04, 0.12) | Colour where the water is `DepthRange` deep or more |
| `MaxOpacity` | 01 Depth Colour | 0.9 | Opacity over deep water. 0 = invisible, 1 = solid |

**Checkpoint:** the shoreline fades smoothly into the terrain with no hard edge, because the opacity is 0 where the depth is 0.

### 5.3 Stage 2 - Animated Foam Edge with Falloff

<!-- Unreal screenshot of MM_Env_Water02FoamEdge_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_02_foam_edge.png" alt="The same unlit water with a white foam band around every shoreline. The band's outer border is ragged" width="700">

**Material:** `MM_Env_Water02FoamEdge_Trans`.

Foam forms where water is shallow, so a band where the depth is below `EdgeWidth` is a good start. On its own that band follows a depth contour exactly, and the eye picks up the even width at once. Two changes fix it:

- **A noisy threshold.** The band ends at `EdgeWidth * (1 + (noise - 0.5) * EdgeNoise)` instead of at `EdgeWidth`. The noise is sampled in world space, so the border wanders in and out along the shore. `SmoothStep` around the threshold, widened by `EdgeSoftness`, gives the border a soft edge.
- **A falloff.** Real foam is densest where the wave breaks and thins out towards open water. `Power(Saturate(1 - depth / outerEdge), FoamFalloff)` is 1 at the shore and 0 at the outer border, so the foam fades from solid to nothing across the band.

The noise moves in two ways. Adding `Time * NoiseSpeed` along (1, 0.5, 0) slides the pattern across the water. Adding `Time * NoiseEvolve` along (0, 0, 1) moves the sample point up through the 3D noise, which makes the border change shape in place instead of only sliding. Dividing the position by `NoiseSize` sets the size of the wiggles in cm.

**Graph:**

1. `Time -> Multiply.A`, `NoiseSpeed -> Multiply.B`, then `Multiply` by `Constant3Vector` (1, 0.5, 0). This is the slide.
2. `Time -> Multiply.A`, `NoiseEvolve -> Multiply.B`, then `Multiply` by `Constant3Vector` (0, 0, 1). This is the evolve.
3. `Absolute World Position -> Add.A`, slide `-> Add.B`, then `Add` the evolve, then `Divide` by `NoiseSize`.
4. `Divide -> Noise.Position`. On the `Noise` node set **Scale** 1, **Levels** 4, **Turbulence** off, **Output Min** 0 and **Output Max** 1. <!-- VERIFY: the Noise node input pin is labelled Position in UE 5.7 -->
5. `Noise - 0.5`, `* EdgeNoise`, `+ 1`, `* EdgeWidth`. This is the threshold.
6. `threshold - EdgeSoftness -> SmoothStep.Min`, `threshold + EdgeSoftness -> SmoothStep.Max`, water depth `-> SmoothStep.Value`, then `OneMinus`. This is the band.
7. `depth / (threshold + EdgeSoftness)`, `OneMinus`, `Saturate`, `Power.Base`, `FoamFalloff -> Power.Exp`. This is the falloff.
8. `band * falloff` gives `foam`.
9. `Lerp(body, EdgeColour, foam) -> Emissive Color`, where `body` is the stage 1 colour.
10. `Max(opacity, foam * FoamOpacity) -> Opacity`, so foam stays visible over clear shallow water.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `EdgeWidth` | 02 Foam Edge | 45 | Average width of the foam band, measured as water depth in cm |
| `EdgeNoise` | 02 Foam Edge | 1.2 | How much the noise varies the band width. 0 = even band, 1 = width varies by +/-50% |
| `EdgeSoftness` | 02 Foam Edge | 4 | Blur of the foam border, in cm. Small = crisp edge |
| `FoamFalloff` | 02 Foam Edge | 1.5 | How quickly the foam fades from the shore out to its border. 1 = even fade, higher = hugs the shore |
| `NoiseSize` | 02 Foam Edge | 60 | Size of the wiggles along the foam border, in cm. Smaller = finer, busier border |
| `NoiseSpeed` | 02 Foam Edge | 3 | How fast the edge pattern slides sideways, in cm per second. 0 = no sliding |
| `NoiseEvolve` | 02 Foam Edge | 8 | How fast the edge shape changes in place, in cm per second through the 3D noise. 0 = frozen shape |
| `EdgeColour` | 02 Foam Edge | (0.95, 0.98, 1.0) | Colour of the foam. Near white reads as foam |
| `FoamOpacity` | 02 Foam Edge | 0.9 | Opacity of the foam, so it shows where the shallow water is clear |

**Checkpoint:** set `EdgeNoise` to 0 and the foam becomes an even ribbon. Set it back to 1.2 and the border breaks up and slowly changes shape.

### 5.4 Stage 3 - Lighting and Fresnel

<!-- Unreal screenshot of MM_Env_Water03LitFresnel_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_03_lit_fresnel.png" alt="The water is now lit. It reflects the sky and grows more opaque and reflective towards the horizon" width="700">

**Material:** `MM_Env_Water03LitFresnel_Trans`. **Shading Model** `Default Lit`. Under **Translucency**, **Lighting Mode** `Surface ForwardShading` and **Screen Space Reflections** on. <!-- VERIFY: the Screen Space Reflections checkbox under Translucency in UE 5.7 -->

Unlit water cannot reflect the sky, so it looks painted on. Lit water reflects the sky and the sun. `Surface ForwardShading` lights the surface per pixel, with sharp highlights. The other translucency lighting modes light it per volume and blur the result, which suits smoke rather than a smooth surface.

The colour now goes into **Base Color** instead of **Emissive Color**, and two constants become parameters:

- `Specular` 0.25. Unreal maps Specular 0.5 to 4% reflectance, so 0.25 gives the 2% that water reflects when you look straight down.
- `Roughness` 0.05, so the sky reflection stays sharp.

**Fresnel** handles the angle. Looking straight down at water you see the floor. Looking across it you see mostly reflected sky. Adding `Fresnel * FresnelOpacity` to the opacity makes distant water more opaque, so the reflection is not washed out by the floor showing through.

**Graph:**

1. `FresnelExponent -> Fresnel.ExponentIn`. Leave the **Normal** input empty, so later stages can bend the Fresnel with the water normal.
2. `Fresnel -> Multiply.A`, `FresnelOpacity -> Multiply.B`.
3. Stage 2 opacity `-> Add.A`, `Multiply -> Add.B`, `Add -> Saturate`, then `Max` with the foam opacity `-> Opacity`.
4. Colour `-> Base Color`, `Specular -> Specular`, `Roughness -> Roughness`.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `FresnelExponent` | 03 Lighting | 5 | How quickly reflection rises towards grazing angles. 5 matches real water |
| `FresnelOpacity` | 03 Lighting | 0.6 | How opaque the water becomes at grazing angles, where it mostly reflects |
| `Specular` | 03 Lighting | 0.25 | Reflectance facing the camera. 0.25 gives water its real 2% reflectance |
| `Roughness` | 03 Lighting | 0.05 | Surface roughness. Low = sharp sky reflections and a tight sun highlight |

**Cost:** about 285 to about 1466 pixel instructions. The graph barely grew. The cost is the lighting, reflection and fog work that a lit translucent pixel does in the translucency pass. Check the cost of any lit translucent material before you use it over a large part of the screen.

**Checkpoint:** orbit the camera low over the water. Distant water turns into a mirror of the sky, while the water at your feet stays see-through.

### 5.5 Stage 4 - Two Panning Normals

<!-- Unreal screenshot of MM_Env_Water04Ripples_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_04_ripples.png" alt="Lit water covered in small ripples that break up the sky reflection into glints" width="700">

**Material:** `MM_Env_Water04Ripples_Trans`.

A flat mirror is not water. A normal map adds ripples. The plane is large, so its UVs are no use: the ripples would stretch with the mesh. Sample the normal map with **world-space UVs** instead, `AbsoluteWorldPosition.xy / RippleSize`, so one tile is always `RippleSize` cm across whatever the mesh.

One panning normal map looks like a picture sliding across the water. Two copies fix this. They pan in different directions, and the second is 0.62 times the size of the first. The ratio is not a simple fraction, so the two patterns never repeat together. Notes 07 section 5.3 uses `Panner` nodes for the same idea. This material instead adds `Time * RippleSpeed * direction` to the world position before dividing, so `RippleSpeed` is in cm per second and does not change when you change `RippleSize`.

Adding two normal maps and normalising flattens the detail. A **whiteout blend** keeps it: add the two XY slopes and multiply the two Z values, `float3(a.xy + b.xy, a.z * b.z)`. Finally, lerp from a flat normal (0, 0, 1) to the blend by `RippleStrength` and normalise.

**Graph:**

1. `Absolute World Position -> ComponentMask` (R, G).
2. `Time * RippleSpeed`, then `Multiply` by `Constant2Vector` (0.8, 0.6) for pan 1 and by (-0.7, 0.5) for pan 2.
3. `Add` each pan to the mask. `Divide` the first by `RippleSize` and the second by `RippleSize * 0.62`.
4. Each result `-> TextureSample.UVs`, with **Texture** `T_Water_Normal` from `/Game/GD/Shared/Textures/Water` and **Sampler Type** `Normal`.
5. Whiteout blend: `ComponentMask` (R, G) of both samples `-> Add`, `ComponentMask` (B) of both `-> Multiply`, then `Append` (`Add -> A`, `Multiply -> B`).
6. `Constant3Vector` (0, 0, 1) `-> Lerp.A`, `Append -> Lerp.B`, `RippleStrength -> Lerp.Alpha`, then `Normalize -> Normal`.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `RippleSize` | 04 Ripples | 400 | Size of one tile of the ripple normal map, in cm |
| `RippleSpeed` | 04 Ripples | 20 | How fast the ripples move, in cm per second |
| `RippleStrength` | 04 Ripples | 0.6 | Bumpiness of the ripples. 0 = flat mirror, 1 = full normal map |

**Checkpoint:** watch one patch of water for ten seconds. You should not be able to point to a pattern that repeats.

### 5.6 Stage 5 - Refraction

<!-- Unreal screenshot of MM_Env_Water05Refraction_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_05_refraction.png" alt="The rippled water from stage 4, now with the terrain under the surface visibly bent by the ripples" width="700">

<!-- Unreal close-up screenshot of MM_Env_Water05Refraction_Trans near the shore -->
<img src="../assets/images/water/water_stage_05_refraction_closeup.png" alt="Close-up of shallow water near the shore. The rock under the surface is distorted by the ripple normals" width="700">

**Material:** `MM_Env_Water05Refraction_Trans`. **Refraction Method** `Index Of Refraction`.

Light bends as it enters water, so the floor appears shifted and wobbles with the surface. With **Refraction Method** set to `Index Of Refraction`, Unreal offsets the scene behind the water using the pixel normal and the index you give it. Water's index is 1.33. A value of 1 means no bending.

Refraction reuses the ripple normals from stage 4. Without them a flat surface would refract evenly and the effect would be invisible. Look at the close-up near the shore, where the distortion is easiest to see.

**Graph:**

1. `RefractionIOR -> Refraction`.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `RefractionIOR` | 05 Refraction | 1.33 | Index of refraction. 1 = no bending, 1.33 = water |

**Cost:** the instruction count does not change. Refraction is drawn in a separate distortion pass that re-reads the scene colour, so its cost appears in `stat GPU` rather than in the **Stats** panel. <!-- VERIFY: the distortion pass is listed by name in stat GPU in UE 5.7 -->

**Checkpoint:** set `RefractionIOR` to 1, and the floor stops moving. Set it to 1.33, and it wobbles again.

### 5.7 Stage 6 - Beer-Lambert Absorption

<!-- Unreal screenshot of MM_Env_Water06Absorption_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_06_absorption.png" alt="The water now shifts from clear near the shore through cyan to deep blue, with a more natural gradient than the earlier stages" width="700">

**Material:** `MM_Env_Water06Absorption_Trans`. This stage replaces the stage 1 colour section.

The stage 1 lerp between two colours is a straight line. Real water absorbs light exponentially, and absorbs each colour at a different rate. The **Beer-Lambert law** gives the fraction of light that survives a distance `d` through water:

`T = exp(-Absorption * d)`

`Absorption` is a colour, one rate per channel, in absorption per metre. Water absorbs red fastest and blue slowest. In shallow water all three channels survive and the water is clear. A little deeper, the red has gone and the water is cyan. Deep down, only blue is left. The colour change comes from the law itself, with no hand-picked middle colour.

`T` is a vector, so `Lerp(ScatterColour, ClearColour, T)` mixes each channel separately. Where little light survives, you see `ScatterColour`, the light that deep water scatters back. The opacity is one minus the average of `T`, so the water turns opaque as the light runs out.

**Graph:**

1. Water depth `-> Divide` by 100, to convert cm to metres.
2. `Absorption -> ComponentMask` (R, G, B). `Divide -> Multiply.A`, `ComponentMask -> Multiply.B`.
3. `Multiply` by -1, then `Exponential`. This is `T`. <!-- VERIFY: the Exponential node palette name in UE 5.7 -->
4. `ScatterColour -> Lerp.A`, `ClearColour -> Lerp.B`, `T -> Lerp.Alpha`. This replaces the stage 1 colour.
5. `T -> Dot.A`, `Constant3Vector` (0.333, 0.333, 0.333) `-> Dot.B`, then `OneMinus`, then `Multiply` by `MaxOpacity`. This replaces the stage 1 opacity.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `Absorption` | 06 Absorption | (3.0, 1.0, 0.5) | How much of each colour is absorbed per metre of water (R, G, B). Red highest, blue lowest. Range 0-3 |
| `ScatterColour` | 06 Absorption | (0.0, 0.03, 0.1) | Colour of light scattered back by deep water. This is what you see where little light survives |
| `ClearColour` | 06 Absorption | (0.55, 0.9, 0.9) | Colour of the water where almost no light has been absorbed yet (very shallow) |
| `MaxOpacity` | 06 Absorption | 0.95 | Opacity once nearly all light is absorbed. 0 = invisible, 1 = solid |

`DepthRange`, `ShallowColour` and `DeepColour` no longer exist from this stage on.

**Checkpoint:** set `Absorption` to (1, 1, 1), and the water only gets darker with depth, with no change of hue. The difference between the channel rates is what creates the hue.

### 5.8 Stage 7 - World Position Offset Swell

<!-- Unreal screenshot of MM_Env_Water07Swell_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_07_swell.png" alt="The water surface now rises and falls in broad swells. The sky reflection and the foam band follow the waves" width="700">

**Material:** `MM_Env_Water07Swell_Trans`. **Mesh:** `SM_Water_Plane`.

**World Position Offset** moves vertices, so the surface needs enough of them. A flat quad has four vertices and cannot show a wave. `SM_Water_Plane` is a densely subdivided plane. Its bounds are extended by 60 cm up and down, so it is not culled when the waves lift it above its original box (Notes 06 section 5.5).

Each wave is a sine travelling along a direction `D`:

- `cycles = (dot(xy, D) - Time * SwellSpeed) / SwellLength`
- `height = SwellHeight * sin(2 * pi * cycles)`

The `Sine` node has a **Period** of 1 by default, so it already includes the `2 * pi`. Two waves in different directions, the second half as high and 0.55 times as long, stop the swell looking like corrugated metal.

Moving vertices does not change the normal. Lighting would still treat the surface as flat, so the reflection would not follow the waves (Notes 06 section 5.4). The slope of a sine is a cosine, so each wave also gives its own gradient:

- `slope = SwellHeight * 2 * pi / SwellLength * cos(2 * pi * cycles) * D`

The normal of a height field is `normalize(-slope.x, -slope.y, 1)`. It is whiteout-blended with the ripple normal from stage 4. That works because the plane lies flat, so its tangent space lines up with world space.

Because `PixelDepth` now includes the offset, the depth under each pixel changes as the waves pass. The foam band and the depth colour ride up and down with the swell for free.

**Graph** (for one wave, repeat with the second set of constants and add the results):

1. `Absolute World Position -> ComponentMask` (R, G) `-> Dot.A`, `Constant2Vector` direction `-> Dot.B`. Wave 1 uses (1, 0.3), wave 2 uses (-0.4, 0.92), both normalised.
2. `Time * SwellSpeed -> Subtract.B`, `Dot -> Subtract.A`, then `Divide` by the length. This is `cycles`.
3. `Sine(cycles) * height` is the wave height. `Cosine(cycles) * (height / length * 6.283185) * direction` is the wave slope.
4. Wave 2 uses `SwellHeight * 0.5` and `SwellLength * 0.55`.
5. `Add` the two heights, `Multiply` by `Constant3Vector` (0, 0, 1) `-> World Position Offset`.
6. `Add` the two slopes, `Multiply` by -1, `Append` a `Constant` of 1, then `Normalize`.
7. Whiteout-blend the swell normal with the stage 4 ripple normal, `Normalize -> Normal`.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `SwellHeight` | 07 Swell | 6 | Height of the main swell wave, in cm. The second wave is half as high |
| `SwellLength` | 07 Swell | 700 | Distance between crests of the main wave, in cm. The second wave is 0.55 times as long |
| `SwellSpeed` | 07 Swell | 80 | How fast the crests travel, in cm per second |

**Cost:** the vertex shader goes up to 377 instructions. This runs once per vertex, not per pixel, so a dense plane is still cheap compared with the pixel work.

**Checkpoint:** raise `SwellHeight` to 30. The crests catch the sky reflection, and the foam band moves in and out with each wave.

### 5.9 Stage 8 - Shoreline Foam Lines and Baked Noise

<!-- Unreal screenshot of MM_Env_Water08ShoreFoam_Trans in Lvl_WaterStages -->
<img src="../assets/images/water/water_stage_08_shore_foam.png" alt="The finished water. Broken white lines of foam run parallel to each shoreline in the shallows" width="700">

<!-- Unreal close-up screenshot of MM_Env_Water08ShoreFoam_Trans near the shore -->
<img src="../assets/images/water/water_stage_08_shore_foam_closeup.png" alt="Close-up of the shallows. Several broken foam lines follow the depth contours towards the shore" width="700">

**Material:** `MM_Env_Water08ShoreFoam_Trans`.

This stage makes two changes.

**Baked noise.** The `Noise` node evaluates four octaves of procedural noise for every water pixel. Stage 8 swaps it for two samples of `T_Noise_Macro` from `/Game/GD/Shared/Textures/Noise`, drifting in different directions and averaged. Like the ripples, the second sample is 0.71 times the size of the first, so the pair never repeats. Two drifting layers also change the border's shape over time, which replaces `NoiseEvolve`. The noise texture holds data, not colour, so it is not sRGB, and the samples use **Sampler Type** `Linear Grayscale`. The supplementary note [Noise in Unreal materials](unreal-material-noise.md) covers when baking pays off.

**Shore lines.** Waves arriving at a beach leave lines of foam parallel to the shore. The depth contours already run parallel to the shore, so a sine of the depth gives a set of lines that follow them:

- `phase = depth / LineSpacing - Time * LineSpeed`
- `lines = SmoothStep(0.75, 1, sin(phase))`

`SmoothStep` keeps only the peaks of the sine, so you get thin lines rather than stripes. Subtracting time moves each line towards shallower water, so the lines roll in. The same noise breaks the lines into pieces, and `1 - depth / LineRange` fades them out in deep water. The result is combined with the foam edge by `Max`, so lines and edge never add up to more than full foam.

**Graph:**

1. `Absolute World Position -> ComponentMask` (R, G).
2. `Time * NoiseSpeed`, then `Multiply` by `Constant2Vector` (1, 0.4) for drift 1 and by (-0.5, 0.9) for drift 2.
3. `Add` each drift to the mask. `Divide` the first by `NoiseSize` and the second by `NoiseSize * 0.71`.
4. Each result `-> TextureSample.UVs` with **Texture** `T_Noise_Macro` and **Sampler Type** `Linear Grayscale`.
5. `Add` the two **R** outputs, `Multiply` by 0.5. This replaces the `Noise` node from stage 2.
6. Water depth `/ LineSpacing`, `Subtract` `Time * LineSpeed`, `Sine`, `SmoothStep` (**Min** 0.75, **Max** 1).
7. Noise `-> SmoothStep` (**Min** 0.4, **Max** 0.6). This is the breakup.
8. Water depth `/ LineRange`, `Saturate`, `OneMinus`. This is the shore fade.
9. `Multiply` the lines, breakup and fade, then `Multiply` by `LineStrength`.
10. `Max(stage 2 foam, lines)` becomes the new `foam`, which feeds the colour lerp and the opacity exactly as before.

| Parameter | Group | Default | Description |
|:---|:---|:---|:---|
| `NoiseSize` | 02 Foam Edge | 120 | Size of the baked noise across the water, in cm. Smaller = finer, busier border |
| `NoiseSpeed` | 02 Foam Edge | 6 | How fast the two noise layers drift past each other, in cm per second. Their drift is what makes the border change shape |
| `LineSpacing` | 08 Shoreline Foam | 40 | Depth in cm between one foam line and the next |
| `LineSpeed` | 08 Shoreline Foam | 0.25 | How many lines reach the shore per second. 0 = still lines |
| `LineRange` | 08 Shoreline Foam | 220 | Depth in cm beyond which no foam lines appear |
| `LineStrength` | 08 Shoreline Foam | 0.8 | Brightness of the foam lines. 0 = off |

`NoiseEvolve` no longer exists from this stage on.

**Cost:** about 1537 to about 1482 pixel instructions, despite adding the shore lines. Two texture samples cost less than four octaves of procedural noise.

**Checkpoint:** set `LineStrength` to 0 and compare the instruction counts in the **Stats** panel against stage 7. Stage 8 is still cheaper.

---

## 6. Worked Example

Rebuild stage 2 from stage 1, then check your version against the supplied stage 2.

1. In the Content Browser, go to `/Game/GD/Shared/Supplementary/Water/Materials`. Right-click `MM_Env_Water01DepthColour_Trans` and choose **Duplicate**. Move the copy to `/Game/Student/Notes07/MyWork` and name it `MM_Env_WaterFoam_Trans`. You work on a copy because everything under `/Game/GD` belongs to the module.
2. Open `/Game/GD/Shared/Supplementary/Water/Levels/Lvl_WaterStages`, select the `Water` actor and drag your material onto it. The water should look exactly like the stage 1 screenshot.
3. Build the foam band without noise first: `EdgeWidth` 45, `SmoothStep` with **Min** `EdgeWidth - 4`, **Max** `EdgeWidth + 4`, **Value** the water depth, then `OneMinus`. Wire it temporarily into **Emissive Color**. You should see an even white ribbon around each shore and black elsewhere. Checking a layer on its own like this is the habit from Notes 07 section 5.1.
4. Add the noise from section 5.3, steps 1 to 5, and feed the threshold into the `SmoothStep`. The ribbon's outer edge breaks up and moves.
5. Add the falloff from step 7 and multiply it in. The foam is now solid at the shore and fades outwards.
6. Wire the foam into the colour `Lerp` and the opacity `Max` (steps 9 and 10), and reconnect **Emissive Color** to the `Lerp`.
7. Open `MM_Env_Water02FoamEdge_Trans` next to yours. Compare the **Stats** panels. They should be within a few instructions of each other.
8. Promote any constants you left as numbers to parameters with a group and a description. Then right-click your material, choose **Create Material Instance** and tune the foam live.

---

## 7. Common Pitfalls

| Pitfall | Symptom | Fix |
|:---|:---|:---|
| Material left as `Opaque` | `SceneDepth` errors in the Stats panel, or the whole water is one flat colour | Set **Blend Mode** to `Translucent`, because only translucent materials can read the depth buffer |
| Normal map sampled with mesh UVs | Ripples stretch or jump at the edges of each water tile | Sample with `AbsoluteWorldPosition.xy / RippleSize`, so the pattern is the same size everywhere |
| One panning normal map | The water looks like a picture sliding in one direction | Add a second sample at a different size and direction and blend the two |
| Normals blended with a plain `Add` | The ripples look weaker after blending | Use a whiteout blend, `float3(a.xy + b.xy, a.z * b.z)`, so both sets of slopes survive |
| Noise texture sampled as `Color` | The material fails to compile with a sampler type error on the noise sample | Set **Sampler Type** to `Linear Grayscale`, because the noise holds data, not colour |
| WPO on a low-poly plane | The swell parameters change nothing, or the water moves as a single tilted sheet | Use a densely subdivided plane such as `SM_Water_Plane` |
| WPO without a matching normal | The surface moves but the reflection stays flat | Build the normal from the wave slope and blend it into **Normal** |
| Water disappears near the screen edges after adding the swell | The plane is culled because its bounds do not include the offset | Extend the mesh bounds, or raise **Bounds Scale** on the component (Notes 06 section 5.5) |
| Shore lines invisible | No lines appear even with `LineStrength` at 1 | Make `LineRange` larger than the foam band, otherwise the edge foam covers the lines |
| Shore lines travel out to sea | The lines move away from the shore | Subtract `Time * LineSpeed` from the phase instead of adding it |

---

## 8. Exercises

1. **Tune a lake.** Make a Material Instance of stage 8 and tune it to look like a muddy lake: brown `ScatterColour`, high absorption in all channels, no shore lines. Name the parameters you changed and say why.
2. **Cost budget.** You have a budget of 600 pixel instructions for the water on a mobile platform. Pick the highest stage that fits, and list which later layers you could still add on top without lighting it.
3. **Fresnel normal.** In a copy of stage 4, connect `Constant3Vector` (0, 0, 1) to the **Normal** input of `Fresnel`. Describe what happens to the opacity at grazing angles, and explain why.
4. **Shore line width.** Add a `LineWidth` parameter that replaces the 0.75 in the shore-line `SmoothStep`. Explain why values closer to 1 give thinner lines.
5. **Third swell wave.** Add a third wave in a new direction to stage 7. Check that the normal still matches the motion.

---

## 9. Reflective Questions

1. Stage 1 already reads as water from a distance. Which stage made the biggest visual difference for its cost, and which made the smallest?
2. Stage 6 removes three parameters and adds four. Is the physically based version easier or harder for an artist to tune than the two-colour lerp? Why?
3. The foam edge, the depth colour and the shore lines all follow the same depth signal. What would break if the terrain under the water were replaced by a flat floor?
4. Stage 8 replaces procedural noise with a texture. When would you go the other way, from a texture to procedural noise?
5. Which of these stages would you move into a separate material function so that other water materials could reuse them?

---

## 10. How This Builds

- **Notes 06** introduced every input this material reads: `SceneDepth`, `PixelDepth`, World Position Offset and the normals after WPO.
- **Notes 07** builds a shorter version of this water in one demo, as an example of planning a composite effect. Use this document to see each layer in isolation.
- **Lab 11** asks you to build your own water. Use the stages here as a reference for what each layer should look like before you add the next.
- **Notes 09 and 10** move into HLSL. The whiteout blend and the wave maths are good candidates for a `Custom` node, because each is several nodes in the graph but one line of code.

---

## 11. Glossary

| Term | Meaning |
|:---|:---|
| **Composite effect** | One material made of several simple techniques layered together |
| **Water depth** | `SceneDepth - PixelDepth`: the distance through the water from the surface to the opaque scene behind it, in cm |
| **Noisy threshold** | A cut-off value varied by noise, so a band that follows a contour gains an irregular border |
| **Surface ForwardShading** | A translucency lighting mode that lights each pixel like an opaque surface, with sharp highlights, at a higher cost |
| **Fresnel** | The rise in reflection towards grazing viewing angles |
| **World-space UVs** | Texture coordinates taken from world position, so a texture keeps the same size on any mesh |
| **Whiteout blend** | A normal blend that adds the XY slopes and multiplies the Z values of two normal maps, so neither flattens the other |
| **Index of refraction** | How much a material bends light passing into it. 1 for air, 1.33 for water |
| **Beer-Lambert law** | `T = exp(-absorption * distance)`: the fraction of light that survives a path through an absorbing medium |
| **World Position Offset** | A material output that moves each vertex, evaluated in the vertex shader |
| **Bounds** | The box used to decide whether a mesh is on screen. Offsetting vertices outside it can make the mesh disappear |
| **Baked noise** | Noise rendered into a texture once, so the material samples it instead of computing it |
| **Named reroute** | A pair of nodes that passes a value from one part of a graph to another by name, without a wire: one declaration takes the value in, and any number of usages give it back |
