# OPT07 Generate the painted landscape, jungle, and spline road

## META

```yaml
spec: UE5-SPEC/2.0
id: OPT07
required: false
domain: pcg_landscape_and_jungle_road
source_episodes: [288, 289, 290, 291, 292, 293, 294, 295, 296, 297, 298, 299, 300, 301, 302, 303, 304, 305, 306, 307]
target_engine: "UE 5.4+"
profile_mode: parameterized
```

## REQUIRES

- Enable PCG and use an Open World level with a loaded Landscape and PlayerStart. The course PIE binding is CORE01's GameMode. A host map can supply its own `${DEMO_GAME_MODE}` and PlayerStart.
- Mount the Landscape bundle and resolve its three custom hierarchy assets. Resolve the engine ScaleByDensity element and Level To PCG editor action in the target editor.
- The designated Landscape must expose the `Layer_7_no_plants` weight as Float at projected points and supply the `Landscape` graph input for both spline graphs.

## PROVIDES

- `Level02` with weight-blended paint targets and two `PCG_Basics` volumes.
- `cmp.jungle_spline_pcg` generates trees per closed `BP_JungleSpline` instance. `cmp.road_spline_pcg` generates road dressing per open `BP_Road` instance.
- `data.road_sample_points` exports tagged and indexed `PCGS_RoadSample.Points` from the `RoadSample` level instance for `PCG_Road`.

## ASSETS_USED

- `opt.pcg.archive_bundle`
- `opt.pcg.basics`
- `opt.pcg.layer_info.layer_1`
- `opt.pcg.layer_info.layer_1_puddles`
- `opt.pcg.layer_info.layer_2`
- `opt.pcg.layer_info.layer_2_no_plants`
- `opt.pcg.layer_info.layer_2_puddles`
- `opt.pcg.layer_info.layer_3`
- `opt.pcg.layer_info.layer_3_no_plants`
- `opt.pcg.layer_info.layer_3_puddles`
- `opt.pcg.layer_info.layer_4`
- `opt.pcg.layer_info.layer_4_puddles`
- `opt.pcg.layer_info.layer_5`
- `opt.pcg.layer_info.layer_5_puddles`
- `opt.pcg.layer_info.layer_6`
- `opt.pcg.layer_info.layer_6_puddles`
- `opt.pcg.layer_info.layer_7`
- `opt.pcg.layer_info.layer_7_puddles`
- `opt.pcg.template.open_world`
- `opt.pcg.template.sky_sphere`
- `core.level.main`
- `opt29.apply_hierarchy`
- `opt29.bough_02`
- `opt29.bough_03`
- `opt29.clover_01`
- `opt29.clover_02`
- `opt29.clover_03`
- `opt29.copy_hierarchy`
- `opt29.debug_cube`
- `opt29.fallen_log`
- `opt29.fern_01`
- `opt29.fern_02`
- `opt29.fern_group_01`
- `opt29.fern_group_02`
- `opt29.flower_01`
- `opt29.flower_02`
- `opt29.jungle_bp`
- `opt29.jungle_graph`
- `opt29.jungle_tree`
- `opt29.landscape_material`
- `opt29.layer1_no_plants`
- `opt29.layer7_no_plants`
- `opt29.level02`
- `opt29.level_to_pcg`
- `opt29.nettle_02`
- `opt29.pcg_asset`
- `opt29.post_copy_indices`
- `opt29.road_bp`
- `opt29.road_graph`
- `opt29.road_sample`
- `opt29.road_sample_settings`
- `opt29.sample_large_cluster`
- `opt29.sample_medium_cluster`
- `opt29.sample_side`
- `opt29.sample_tree_02`
- `opt29.sample_tree_03`
- `opt29.scale_by_density`
- `opt29.small_rock_01`
- `opt29.small_rock_02`
- `opt29.small_rock_material`
- `opt29.weath_01`
- `opt29.weath_02`

Resolve the additional mounted package dependencies through the bundle's member_asset_ids.

## SPEC

### Install the landscape content

1. Place all five volumes `288 - 287.Landscape.part1.rar` through `288 - 287.Landscape.part5.rar` together. Extract from part1 and copy the top-level `Landscape` subtree directly into the project `Content` directory. The mount must read `/Game/Landscape` with `Megascans`, `MSPresets`, `PCG`, and `STF` children (288 02:07, 02:45, 03:26, frame_verified).
2. Save All. In Edit > Plugins search `PCG`, enable `Procedural Content Generation Framework (PCG)`, `Procedural Content Generation Framework (PCG) External Data Interop`, and `Procedural Content Generation Framework (PCG) Geometry Script Interop`. Restart. Confirm a PCG Graph is available in the Content Browser Create menu.

### Create and initialize Level02

1. File > New Level > Open World > Create. Save Current Level As `/Game/Levels/Level02`. In World Settings > Game Mode set GameMode Override to `${DEMO_GAME_MODE}` (course `BP_LyraGameMode`). In an environment-only host, bind its own PIE GameMode. Verify the existing pawn appears in PIE (289 00:25-01:33). The template supplies the Landscape, lighting and PlayerStart.
2. Select the main `Landscape` actor in the Outliner. Set Details > Landscape Material to `M_landscape_pro_v2` (289 01:51-02:08, frame_verified). Enable Edit Layers is checked in the template. Keep the displayed edit layers `Base Landscape` and `Flat Middle`, both with alpha `1.0`. Paint on the selected `Base Landscape` layer with Painting Restriction `None`.
3. Enter Landscape Mode > Paint > Target Layers. For `Layer_1` first, then each target exposed by that material, use `+` > `Weight-Blended Layer (normal)`. Accept the matching `<target>_LayerInfo` and save under `/Game/Levels/Level02_sharedassets`. Confirm the first assignment resolves the uninitialized dark landscape and renders the initial grass. The setup has the following frame-verified target rows (289 03:05-06:45).

| Target names | Layer Info |
|---|---|
| `Layer_1`, `Layer_1_no_plants`, `Layer_1_Puddles` | Match each name plus `_LayerInfo` |
| `Layer_2`, `Layer_2_no_plants`, `Layer_2_Puddles` | Match each name plus `_LayerInfo` |
| `Layer_3`, `Layer_3_no_plants`, `Layer_3_Puddles` | Match each name plus `_LayerInfo` |
| `Layer_4`, `Layer_4_Puddles` | Match each name plus `_LayerInfo` |
| `Layer_5`, `Layer_5_Puddles` | Match each name plus `_LayerInfo` |
| `Layer_6`, `Layer_6_Puddles` | Match each name plus `_LayerInfo` |
| `Layer_7`, `Layer_7_no_plants`, `Layer_7_Puddles` | Match each name plus `_LayerInfo` |

4. Use Paint with the circle brush. Left drag adds weight to the selected target, Shift+left drag removes it. `Layer_1_Puddles` paints a reflective patch, `Layer_1_no_plants` suppresses grass in the painted region, and `Layer_7` changes the terrain appearance with a `Layer_7_no_plants` variant. Save the initialized map. Stroke coordinates, final weightmap texels and the full serialized set of any offscreen rows have evidence: unobserved. Derive targets from the material's actual target list, choose a grassy area away from PlayerStart to check the paint response and erase the test strokes on the layer that made them. The last recorded brush panel shows Strength `1.0`, Brush Size `1513.528198`, and Falloff `0.204` (289 08:11, frame_verified editor tool state).

### Author the landscape scatter PCG_Basics

1. Create the PCG Graph `PCG_Basics` in `/Game/Landscape/PCG`, then drag it onto the Level02 terrain. The resulting PCGVolume is labelled `PCG_Basics` and includes a PCGComponent. Keep the volume intersecting the landscape in Z. Level02 also shows the PCGWorldActor added by the editor.
2. Author the reconciled graph below. Enter node Details settings as shown. Values that are from multiple episodes describe the last evidenced course editor state (290 03:26-06:06, 292 03:37, 293 04:06-04:09, 294 02:09, 295 03:17, 296 01:12-01:20).

```yaml
graph: PCG_Basics
purpose: Sample the landscape within a volume, vary point transforms and density, then spawn tree meshes on retained points.
evidence: frame_verified
nodes:
  N1: {type: Input, outputs: [In, Input, Actor, Original Actor, Landscape, Landscape Height]}
  N2:
    type: Surface Sampler
    inputs: {Points Per Squared Meter: 0.1, Point Extents: [100.0, 100.0, 100.0], Looseness: 1.0, Unbounded: false, Seed: -266894991}
    outputs: [Out]
  N3:
    type: Transform Points
    inputs: {Apply to Attribute: false, Offset Min: [0.0, 0.0, 0.0], Offset Max: [100.0, 100.0, 100.0], Absolute Offset: false, Rotation Min: [0.0, 0.0, -180.0], Rotation Max: [0.0, 0.0, 180.0], Absolute Rotation: false, Scale Min: [0.5, 0.5, 0.5], Scale Max: [1.0, 1.0, 1.0], Absolute Scale: false, Uniform Scale: true, Recompute Seed: false, Seed: -1745840563}
    outputs: [Out]
  N4:
    type: Attribute Noise
    inputs: {Input Source: "$Density", Output Target: "@Source", Mode: Set, Noise Min: 0.0, Noise Max: 0.5, Invert Source: false, Clamp Result: false, Seed: 209770592}
    outputs: [Out]
  N5:
    type: Density Filter
    inputs: {Lower Bound: 0.0, Upper Bound: 0.5, Invert Filter: false, Debug: false}
    outputs: [Out]
  N6:
    type: Static Mesh Spawner
    inputs: {Mesh Selector Type: PCGMeshSelectorWeighted, Instance Data Packer Type: None, Out Attribute Name: None, Apply Mesh Bounds to Points: true, Seed: 519643286, Enabled: true}
    details:
      Mesh Entries:
        - Descriptor:
            Component Class: HierarchicalInstancedStaticMeshComponent
            Static Mesh: opt29.sample_tree_02
            Mobility: Movable
            Override Materials: []
            Overlay Material: None
          Weight: unobserved
    outputs: [Out]
  N7: {type: Output}
exec: []
data:
  - N1.Landscape -> N2.Surface
  - N2.Out -> N3.In
  - N3.Out -> N4.In
  - N4.Out -> N5.In
  - N5.Out -> N6.In
notes:
  - "[COURSE_LITERAL] Leave sampler Bounding Shape and graph Output unwired. Generation uses the PCGVolume and spawner side effect."
  - "Weight evidence: unobserved. Keep one mesh entry at the editor's default positive weight, or enter a positive weight if a replacement requires it."
```

3. Place a second instance by dragging the same graph into Level02. The second actor is `PCG_Basics2`. Reset its rotation to zero and move the scatter area away from PlayerStart. Latest readable placement for the second volume at 296 01:52 is Location `[-674.845101, -5071.398998, 65.449055]`, Rotation `[0,0,0]`, Scale `[25,25,10]`. The last readable transform of the first in 292 03:39 is Location `[-2212.574534,-66627.153354,3884.434229]`, Rotation `[0,0,0]`, Scale `[25,25,26.152048]`. These are course level positions. For a different terrain, fit each volume's footprint and height to an intersecting landscape patch, keeping PlayerStart clear.
4. For editor readback, `D` toggles Debug on the selected PCG node, `E` toggles Enable, and `A` toggles Inspect. Select the volume's PCG component instance in the graph's debug tree and inspect its `Output: Out` point table. The cyan marker is Debug. The yellow marker is Inspect. Use `Force Regen` when the viewport or inspected data lags. Temporarily turn off the spawner to isolate points. Restore the graph state above after checks.

### Author region actors

1. Create an Actor Blueprint named `BP_JungleSpline` in `/Game/Landscape/Blueprint` (296 02:12-03:18). Add `Spline` (SplineComponent) under `DefaultSceneRoot`. The editor shows relative location and rotation `[0,0,0]`, relative scale `[1,1,1]`, Mobility `Movable`, Parent Socket `None`, Duration `1.0`, Draw Debug on, Default Up Vector `[0,0,1]`, and unset Loop Position override. Check `Closed Loop`. The class supplies data through its component. The visible authoring workflow adds no custom Event Graph or Construction Script logic.
2. Under Class Defaults > Actor > Advanced > Tags, add `Jungle` at index 0 (297 02:23-02:32). Compile and save. This is an Actor Tag (FName). Place the instance `BP_JungleSpline` and two additional instances `BP_JungleSpline2` and `BP_JungleSpline3` in Level02.
3. Select a spline control point on each instance and Alt-drag its translation gizmo to add points. Place at least four distinct points around each desired patch so the final falloff curve can be evaluated. Arrange a non-self-intersecting curved loop on the approximately flat terrain. If interior sampling reports an error, inspect the ends and move or remove a coincident control point. Use the component's closure to join the end to the start. Per-point transforms and tangents have evidence: unobserved. Derive them by tracing the desired three region outlines in the map and verifying that each fills independently. The first, second and third Actor locations shown are `[-459.959524,2650.89701,-0.000105]`, `[1337.866434,8017.361758,-0.000137]` and `[-2274.221806,8030.607907,-0.000097]` respectively, with zero rotation and unit scale (297 04:13, 06:13, 06:32). These positions do not specify the spline point arrays.

### Generate the jungle per actor

Create `/Game/Landscape/PCG/PCG_Jungle`. In `/Game/Landscape/Blueprint/BP_JungleSpline` (Actor), retain `DefaultSceneRoot` and its `Spline` scene component, with Closed Loop enabled and existing Actor Tag `Jungle` intact. Add actor component `PCG`. Set Graph to `PCG_Jungle`, Input Type to `Actor`, `Parse Actor Components` to false, Seed to 42 and Activated to true. Compile and save. Generate from this component per actor. Author Get Spline Data with Actor Filter `Self`, Include Children false and Track Actors Only Within Bounds true. Save and Force Regen. [COURSE_LITERAL] (300 00:49-02:13)

In Level02 edit each forest spline into a closed footprint with at least four control points for the falloff curve. Add points with Alt-drag and use Surface Snapping when positioning or duplicating. Keep the spline near the surface to preserve the distance gradient. The Distance stage runs before projection, so projecting a lifted result down does not recalculate its density. Place independent actors for separate patches. Exact demo spline control-point transforms are `unobserved` (`evidence: unobserved`). Fit them to the intended terrain footprint, ensure closure, then inspect the perimeter and interior with point debug. (298 02:14-03:16, 299 00:16-01:20, 300 02:16-02:43, 301 07:30-08:16)

```yaml
graph: PCG_Jungle
purpose: Sample a closed forest footprint, scale trees by distance-driven density and exclude the painted road.
evidence: frame_verified
nodes:
  N1: {type: Get Spline Data (Self), inputs: {Actor Filter: Self, Include Children: false, Track Actors Only Within Bounds: true, Pass Through Filtered Out Inputs: false}}
  N2: {type: Spline Sampler, section: Interior, inputs: {Dimension: On Interior, Interior Sample Spacing: 100.0, Interior Border Sample Spacing: 100.0, Interior Orientation: Uniform, Treat Spline as Polyline: false, Project Onto Surface: false, Unbounded: false, Interior Density Falloff Curve: [[0.0, 1.0], [1.0, 0.0]]}}
  N3: {type: Spline Sampler, section: Boundary, inputs: {Dimension: On Spline, Mode: Distance, Distance Increment: 100.0, Unbounded: false}}
  N4: {type: Distance, inputs: {Attribute Name: Distance, Output Distance Vector: false, Set Density: true, Maximum Distance: 1000.0, Source Shape: Sphere Bounds, Target Shape: Sphere Bounds}}
  N5: {type: Input, existing: true}
  N6: {type: Projection, inputs: {Project Positions: true, Project Rotations: true, Project Scales: false, Project Colors: false, Attribute List: "", Attribute Mode: Exclude Attributes, Attribute Merge Operation: Target Value}}
  N7: {type: To Point}
  N8: {type: Transform Points, inputs: {Apply to Attribute: false, Offset Min: [-100.0, -100.0, 0.0], Offset Max: [100.0, 100.0, 0.0], Rotation Min: [0.0, 0.0, -180.0], Rotation Max: [0.0, 0.0, 180.0], Scale Min: [1.0, 1.0, 1.0], Scale Max: [1.0, 1.0, 1.0], Uniform Scale: true, Absolute Offset: false, Absolute Rotation: false, Absolute Scale: false, Recompute Seed: false, Seed: 1837986887}}
  N9: {type: Self Pruning}
  N10: {type: Scale by Density, inputs: {Blueprint Element Type: ScaleByDensity, Scale Min: 0.5, Scale Max: 1.0, Density Exp: 1.0, Tracked Actor Tags: [Jungle], Track Actors Only Within Bounds: false, Seed: 2108196181}}
  N11: {type: Point Filter, inputs: {Operator: ">", Target Attribute: Layer_7_no_plants, Use Constant Threshold: true, Type: Float, Float Value: 0.1}}
  N12: {type: Static Mesh Spawner, inputs: {Mesh Selector Type: PCGMeshSelectorWeighted, Apply Mesh Bounds to Points: true, Seed: 1836479535, Mesh Entries: [{Static Mesh: SM_dead-tree01, Component Class: HierarchicalInstancedStaticMeshComponent}]}}
  N13: {type: Output, existing: true}
exec: []
data:
  - N1.Out -> N2.Spline
  - N1.Out -> N3.Spline
  - N2.Out -> N4.Source
  - N3.Out -> N4.Target
  - N4.Out -> N6.In
  - N5.Landscape -> N6.Projection Target
  - N6.Out -> N7.In
  - N7.Out -> N8.In
  - N8.Out -> N9.In
  - N9.Out -> N10.In
  - N10.Out -> N11.In
  - N11.Outside Filter -> N12.In
notes:
  - "[COURSE_LITERAL] Static Mesh Spawner is the side-effect endpoint. Graph Output is unconnected."
  - "N9 Details have evidence: unobserved. Use the node's defaults and confirm that overlapping point bounds are pruned before scaling."
  - "Interior is identified by the visible fill and the interior-only controls. The two curve keys and the Distance sockets are frame verified. Exact curve-key tangent mode has evidence: unobserved. Use a monotonic ramp between the keys and check center-to-edge density."
  - "Read density both before and after projection. Scale by Density must receive the projected point data with the distance-derived density and the Landscape paint attribute available for the next filter."
  - "Bind the single mesh entry from the catalog. Exact Weight has evidence: unobserved. Use one nonzero entry and confirm that each accepted point instantiates that mesh."
```

Paint the road in Landscape Mode > Paint on edit layer `Base Landscape`, target `Layer_7_no_plants`. The authoring example ends with Brush Size 300.0, Brush Falloff 0.116 and Tool Strength 1.0. Paint the traversable strip through the jungle, subtract excess with Shift-paint and regenerate. Inspect `Layer_7_no_plants` on projected points. Points with weight greater than 0.1 take the unused Inside Filter output, while Outside Filter instantiates trees. The road graph places dressing along the open spline. This excludes jungle spawns by sampled weight. A jittered tree footprint can still extend into the corridor at its edge, so fit the painted width to the test pawn and meshes. (301 03:03-06:09, 08:16-09:09)

### Author and capture the road sample

1. Open `Level01` or a flat staging map. Place a character-scale reference outside the capture. Build a short segment along local +X, with two mossy ground strips flanking the corridor. Use the same ground mesh twice, yaw one copy for variation. The outliner suffix `_lod4` is the second actor label. There is one source `_lod3` ground mesh in the archive. Use the floor grid to fit a segment around 350 cm long. Leave appropriate width for two visible wheel paths separated by a narrow strip of clover and small rocks. Ground the mesh bases and tuck large rocks into the two shoulders. (302 00:54-09:45, 303 00:03-00:28, 304 03:08-03:28)
2. Group the sample in Outliner folders. In Details > Actor > Advanced > Tags assign a single Actor Tag per relevant source actor. Leave side strips untagged. These are editor Actor Tags. The conversion produces the corresponding Integer 64 fields with membership represented by nonzero values. (303 00:42-05:50, 305 01:44-02:37)
   
   | Folder | Actor Tag | Actors in reference | Placement |
   |---|---|---:|---|
   | Misc | `Misc` | 17 | Flowers, ferns, nettles, grasses, branches and the two fallen logs on the shoulders |
   | RoadMiddle | `Middle` | 11 | Clover and small rock groups in a narrow center strip |
   | Tree | `Tree` | 2 | `SM_dead-tree02` and `SM_dead-tree03`, one per shoulder |
   | BigRock | `BigRock` | 2 | Nordic Forest medium cluster and large cluster |
   | Side | none | 2 | Two instances of the mossy ground mesh |

3. Select the 34 descendants of the `RoadSample` Outliner folder containing those groups. Use Level > Create Level Instance. Enable External Actors, Pivot Type `Center Min Z`, Pivot Actor `None`. Save as `RoadSample` in `/Game/Landscape/LevelInstances`. Exclude the floor, pawn, spawn point, lights and other test actors from the capture. Judge alignment by duplicating the instance at close spacing in the staging scene. Individual placements, exact counts by mesh variant and anchor height are partly `unobserved` (`evidence: unobserved`). Fit each shoulder to touch or slightly overlap the next segment while keeping the central strip walkable. (303 05:49-08:34)
4. In the Static Mesh Editor enable Show > Simple Collision. On `SM_RockGroup01`, choose Collision > Remove Collision and save. Confirm zero collision primitives. `SM_RockGroup02` already reads zero. Retain the mesh references in the sample. (303 08:49-09:22)
5. On the `RoadSample` level asset, run Scripted Asset Actions > `PCG - Level To PCG Settings`. Save `PCGS_RoadSample` alongside it. Drag it into `PCG_Road` as a settings instance. The node is titled `RoadSample`, Blueprint Element Type is `PCGAsset` and it exposes `Root` and `Points`. Connect `Points`. Leave `Root` unconnected. After changing sampled source geometry or Actor Tags, reconvert and confirm `Mesh`, the four tag attributes and the hierarchy metadata before regenerating. (304 05:01-06:00)

### Restore the hierarchy subgraph asset

Open the archive-supplied `SG_CopyPointsWithHierarchy`. If Blueprint Element Type is `None` as in the course, replace that Execute Blueprint node and select `PostCopyPoints-OffsetIndices`. Restore the pin-level patch below and save. Reuse the archived tail beyond the visible patch. Retain its unmodified settings. (304 06:09-07:37)

```yaml
graph: SG_CopyPointsWithHierarchy
section: Restore the custom Blueprint element
purpose: Rebind the post-copy node and restore the observed connections into the existing suffix.
evidence: frame_verified
nodes:
  N1: {type: Input, existing: true, outputs: [Copy Points Source, Copy Points Target]}
  N2: {type: Copy Points, existing: true}
  N3: {type: "Post Copy Points- Offset Indices", inputs: {Blueprint Element Type: PostCopyPoints-OffsetIndices, Add Random Offset: true, Seed: 1843295389}}
  N4: {type: "IgnoreParentRotation: False", existing: true}
exec: []
data:
  - N1.Copy Points Source -> N2.Source
  - N1.Copy Points Target -> N2.Target
  - N2.Out -> N3.Copy Points Out
  - N1.Copy Points Target -> N3.Copy Points Target
  - N3.Out -> N4.In
notes:
  - "Attributes to Offset shows two collapsed elements. The output of N4 continues to an offscreen node. The entries and the suffix beyond N4 have evidence: unobserved."
  - "Derivation rule: open the supplied asset and read its node defaults and suffix in the target engine. Check that copied ActorIndex and ParentIndex pairs resolve within each repeated sample and that RelativeTransform and Mesh survive."
```

### Create the spline road actor and final PCG graph

Create `BP_Road` as an Actor Blueprint in `/Game/Landscape/Blueprint`. Keep `DefaultSceneRoot`, add `Spline` under it and add actor component `PCG`. Create `PCG_Road` in `/Game/Landscape/PCG`, assign it to the component's Graph, then compile and save. Edit an open spline in Level01 for the initial copy test, then place a `BP_Road` in Level02. Use Alt-drag to extend the spline and position/tune its control points along the painted path. Use the local spline tangent to align each +X sample with the path. (304 00:20-03:55, 307 00:09-01:35)

```yaml
graph: PCG_Road
purpose: Project road samples to the Landscape and instantiate tagged dressings with hierarchy-aware variation.
evidence: frame_verified
nodes:
  N1: {type: Get Spline Data (Self), inputs: {Actor Filter: Self}}
  N2: {type: Spline Sampler, inputs: {Dimension: On Spline, Mode: Distance, Distance Increment: 200.0}}
  N3: {type: Input, existing: true}
  N4: {type: Projection}
  N5: {type: To Point}
  N6: {type: Transform Points, section: Road sample height correction, inputs: {Apply to Attribute: false, Offset Min: [0.0, 0.0, -50.0], Offset Max: [0.0, 0.0, -50.0], Rotation Min: [0.0, 0.0, 0.0], Rotation Max: [0.0, 0.0, 0.0], Scale Min: [1.0, 1.0, 1.0], Scale Max: [1.0, 1.0, 1.0], Absolute Offset: false, Absolute Rotation: false, Absolute Scale: false, Uniform Scale: true, Recompute Seed: false, Seed: 1839297629}}
  N7: {type: RoadSample, inputs: {Original Settings: PCGS_RoadSample, Blueprint Element Type: PCGAsset}, outputs: [Root, Points]}
  N8: {type: SG_CopyPointsWithHierarchy}
  N9: {type: Filter - Point, inputs: {Target Type: Point}}
  N10: {type: Point Filter, section: Misc, inputs: {Operator: ">", Target Attribute: Misc, Use Constant Threshold: true, Type: Integer 64, Int Value: 0}}
  N11: {type: Attribute Noise, section: Misc, inputs: {Input Source: "$Density", Output Target: "@Source", Mode: Set, Noise Min: 0.0, Noise Max: 1.0, Invert Source: false, Clamp Result: false, Seed: 838955637}}
  N12: {type: Density Filter, section: Misc, inputs: {Lower Bound: 0.604, Upper Bound: 1.0, Invert Filter: false}}
  N13: {type: Transform Points, section: Misc, inputs: {Apply to Attribute: true, Attribute Name: RelativeTransform, Offset Min: [-50.0, -10.0, 0.0], Offset Max: [50.0, 10.0, 0.0], Rotation Min: [0.0, 0.0, 0.0], Rotation Max: [0.0, 0.0, 360.0], Scale Min: [0.8, 0.8, 0.8], Scale Max: [1.2, 1.2, 1.2], Absolute Offset: false, Absolute Rotation: false, Absolute Scale: false, Uniform Scale: true, Recompute Seed: false, Seed: 1839297629}}
  N14: {type: Point Filter, section: Tree, inputs: {Operator: ">", Target Attribute: Tree, Use Constant Threshold: true, Type: Integer 64, Int Value: 0}}
  N15: {type: Attribute Noise, section: Tree, evidence: inferred, inputs: {Input Source: "$Density", Output Target: "@Source", Mode: Set, Noise Min: 0.0, Noise Max: 1.0, Invert Source: false, Clamp Result: false, Seed: 838955637}}
  N16: {type: Density Filter, section: Tree, evidence: inferred, inputs: {Lower Bound: 0.604, Upper Bound: 1.0, Invert Filter: false}}
  N17: {type: Transform Points, section: Tree, inputs: {Apply to Attribute: true, Attribute Name: RelativeTransform, Offset Min: [-50.0, -10.0, 0.0], Offset Max: [50.0, 10.0, 0.0], Rotation Min: [0.0, 0.0, 0.0], Rotation Max: [0.0, 0.0, 360.0], Scale Min: [0.8, 0.8, 0.8], Scale Max: [1.2, 1.2, 1.2], Absolute Offset: false, Absolute Rotation: false, Absolute Scale: false, Uniform Scale: true, Recompute Seed: false, Seed: 1839297629}}
  N18: {type: Point Filter, section: BigRock, inputs: {Operator: ">", Target Attribute: BigRock, Use Constant Threshold: true, Type: Integer 64, Int Value: 0}}
  N19: {type: Transform Points, section: BigRock, inputs: {Apply to Attribute: true, Attribute Name: RelativeTransform, Offset Min: [-50.0, -10.0, 0.0], Offset Max: [50.0, 10.0, 0.0], Rotation Min: [0.0, 0.0, 0.0], Rotation Max: [0.0, 0.0, 360.0], Scale Min: [0.8, 0.8, 0.8], Scale Max: [1.2, 1.2, 1.2], Absolute Offset: false, Absolute Rotation: false, Absolute Scale: false, Uniform Scale: true, Recompute Seed: false, Seed: unobserved}}
  N20: {type: Point Filter, section: Middle, inputs: {Operator: ">", Target Attribute: Middle, Use Constant Threshold: true, Type: Integer 64, Int Value: 0}}
  N21: {type: Transform Points, section: Middle, inputs: {Apply to Attribute: true, Attribute Name: RelativeTransform, Offset Min: [-20.0, -20.0, 0.0], Offset Max: [20.0, 20.0, 0.0], Rotation Min: [0.0, 0.0, 0.0], Rotation Max: [0.0, 0.0, 360.0], Scale Min: [0.8, 0.8, 0.8], Scale Max: [1.2, 1.2, 1.2], Absolute Offset: false, Absolute Rotation: false, Absolute Scale: false, Uniform Scale: true, Recompute Seed: false, Seed: 2147483647}}
  N22: {type: Merge}
  N23: {type: Apply Hierarchy, inputs: {Blueprint Element Type: ApplyHierarchy, Point Index Attribute: ActorIndex, Parent Point Index Attribute: ParentIndex, Relative Transform Attribute: RelativeTransform, Hierarchy Depth Attribute: HierarchyDepth, Ignore Parent Rotation Attribute: IgnoreParentRotation, Ignore Parent Scale Attribute: IgnoreParentScale, Skip Transforms: false, Print Missing Parents: false, Seed: 1843295389}}
  N24: {type: Static Mesh Spawner, inputs: {Mesh Selector Type: PCGMeshSelectorByAttribute, Attribute Name: Mesh, Apply Mesh Bounds to Points: true, Seed: 1837790276, Instance Data Packer Type: None, Out Attribute Name: None}}
  N25: {type: Output, existing: true}
exec: []
data:
  - N1.Out -> N2.Spline
  - N2.Out -> N4.In
  - N3.Landscape -> N4.Projection Target
  - N4.Out -> N5.In
  - N5.Out -> N6.In
  - N6.Out -> N8.Copy Points Target
  - N7.Points -> N8.Copy Points Source
  - N8.Out -> N9.In
  - N9.Out -> N10.In
  - N10.Inside Filter -> N11.In
  - N11.Out -> N12.In
  - N12.Out -> N13.In
  - N10.Outside Filter -> N14.In
  - N14.Inside Filter -> N15.In
  - N15.Out -> N16.In
  - N16.Out -> N17.In
  - N14.Outside Filter -> N18.In
  - N18.Inside Filter -> N19.In
  - N18.Outside Filter -> N20.In
  - N20.Inside Filter -> N21.In
  - N13.Out -> N22.In
  - N17.Out -> N22.In
  - N19.Out -> N22.In
  - N21.Out -> N22.In
  - N20.Outside Filter -> N22.In
  - N22.Out -> N23.In
  - N23.Out -> N24.In
notes:
  - "[COURSE_LITERAL] The final BigRock route bypasses the trial noise and density nodes. The final Middle outside output forwards the remaining side strips unchanged."
  - "Transform Points on tagged samples edits RelativeTransform. Apply Hierarchy resolves that attribute against the corresponding parent and sets the spawn transform. The height correction is upstream on the spline targets and edits their point transform."
  - "Tree noise and density settings are inferred from the demonstrated duplication of the working Misc nodes. Derive from the copied nodes and confirm that Tree has both retained and omitted samples."
  - "Road Projection Details have evidence: unobserved. Recreate the displayed Projection with defaults and confirm that a raised sample target is projected onto Landscape before the calibrated Z offset. Keep a Landscape present for this final graph."
  - "BigRock Seed shown at 05:14 is the copied transform seed 1839297629. Its final edited value has evidence: unobserved. Change that seed and regenerate until adjacent rock silhouettes vary while both shoulders retain their rocks."
  - "To Point and Filter - Point are automatic type adapters in the recorded engine. Use matching concrete point outputs and inputs if the target PCG editor generates them automatically."
  - "Static Mesh Spawner is the side-effect endpoint. Graph Output is unconnected."
```

Fit the spline spacing to road geometry. At 200 cm the authored sample overlaps more through curves. Tight bends can still leave gaps or cause local overlap. If reproducing on a different terrain, position the spline along the painted corridor, then inspect straight segments and the tightest bend from above. Match terrain height on slopes before fine-tuning the fixed sample-pivot offset. Place PlayerStart at the test approach, optionally using `Snap Object to View`, and run PIE. (307 01:35-03:45)

## VERIFY

- **A** Read back the map override, Landscape material, and Layer Info assignments. Verify that the two Basics volumes both reference `PCG_Basics` and each Jungle spline owns its own `PCG_Jungle` component.
- **M** Launch PIE in the demo map. Verify the intended pawn appears at PlayerStart. Paint and erase a test puddle and a test no-plants patch on their own target layers. Check that the base cover returns upon erasing.
- **A** Read back the pin endpoints, node settings and exact Actor Tag. Generate PCG_Basics, confirm a tree HISM exists and confirm point offsets, yaw and uniform scale vary when inspecting Transform Points. Point counts depend on seed, volume bounds and surface.
- **A** Read `BP_JungleSpline.PCG` after compile. Assert graph `PCG_Jungle`, Parse Actor Components false and self-scoped Get Spline Data. Instantiate two closed splines and verify independent generation without a shared `PCG_Jungle` volume.
- **A** Inspect forest point data. Sample low density at the perimeter and fully white density past the distance band in a sufficiently wide footprint. Confirm low and full density produce scales 0.5 and 1.0. Inspect before and after Self Pruning to verify overlapping candidates are reduced.
- **A** Paint across a populated forest. Inspect projection data and partition counts. Confirm `Layer_7_no_plants > 0.1` is inside the filter and does not reach the forest Static Mesh Spawner. Confirm unpainted points still spawn.
- **A** Read back `PCGS_RoadSample.Points`, including valid `Mesh`, the four Integer 64 flags and hierarchy metadata. Generate on two targets and confirm each copied hierarchy resolves against its own identifiers. Assert `PCGMeshSelectorByAttribute` reads `Mesh` and spawns the intended mesh types.
- **A** Compare branch counts before and after randomization. Misc and Tree lose a subset. BigRock, Middle and the remaining sides preserve point counts. Vary the user-adjusted seed and confirm the corresponding pattern changes. Inspect `RelativeTransform` after each tagged transform and verify Apply Hierarchy changes the effective instance transforms.
- **M** In Level02, raise a road control point. Verify dressing returns to the terrain after regeneration with Projection active. Traverse the road in PIE, checking for floating sections, misaligned shoulders and player blockage by center rocks. Confirm both small-rock meshes have zero simple collision primitives.
