# CCGen user guide

**CCGen 3.6** generates collision for Static Mesh assets in Unreal Engine 5.9. Open a mesh in the Static Mesh Editor to fit collision shapes, build an exterior surface or convert that surface to simple collision for physics.

[Installation](#installation) · [Choose a mode](#choose-a-mode) · [Quick start](#quick-start) · [Exterior workflow](#exterior-workflow) · [Settings](#settings) · [Examples](#examples) · [Troubleshooting](#troubleshooting)

## Installation

Close Unreal Editor and choose one installation method.

- **From [Fab](https://www.fab.com/)** — Add CCGen to your library. In Epic Games Launcher, open **Unreal Engine → Library → Fab Library**, find CCGen and click **Install to Engine**. Select the engine version used by your project (UE 5.9 for this demo) and click **Install**.
- **From another source** — Extract the compatible plugin into `YourProject/Plugins/CCGen`. Create the `Plugins` folder next to your `.uproject` file if needed. The descriptor should be at `YourProject/Plugins/CCGen/CCGen.uplugin`.

For a source-only package, build the project's Editor target with the matching Unreal Engine C++ toolchain before opening the project.

Open your project and enable **CCGen** under **Edit → Plugins**. Restart the editor if prompted. Open a Static Mesh and look for **CCGen** on the toolbar.

CCGen depends on Unreal's **Geometry Processing** plugin.

[Epic's plugin installation guide](https://dev.epicgames.com/documentation/unreal-engine/working-with-plugins-in-unreal-engine)

## Choose a mode

| What you need | Select in CCGen | Output | Simulate Physics |
| --- | --- | --- | --- |
| Keep openings between bars or separate parts | **Simple Collision from LOD 0** | Boxes, spheres and convex hulls fitted to source geometry | Yes |
| Simulate a prop composed of overlapping parts | **Hybrid** | Convex shapes fitted to a simplified outer surface | Yes |
| Follow the contours of a fixed object with a triangle surface | **Exterior only** | Embedded Complex Collision Mesh | No |

A single convex hull fills the space between any two points inside it. A frame needs several shapes to keep its center open. Unreal can simulate those shapes together as one rigid body. Internal edges in the wireframe can be boundaries between those shapes.

## Quick start

1. Open your project or `CCGenDemo.uproject` in UE 5.9. The demo requires a [separate installation of CCGen](#installation).
2. Open an editable Static Mesh in the Static Mesh Editor. In the demo, try **Content → Meshes → ControlRig_Diamond_3mm**.
3. Click **CCGen** on the toolbar or choose **Collision → CCGen**.
4. Choose **Simple Collision from LOD 0**. Click **Adapt Settings** to analyze the mesh. Review the suggested limits. This step leaves the asset unchanged.
5. Click **Generate**. A successful generation replaces existing simple collision on the asset, affecting every component that uses it. Use **Undo** to revert the change before saving.
6. Check **Collision → Simple Collision**. Rotate the view and check that the center of the frame is open. Save the asset when satisfied.

For a simulated prop, place the mesh in a level, set the component to **Movable**, enable collision for physics and turn on **Simulate Physics**. Test it in Play mode. CCGen edits the asset's collision geometry. The component controls simulation.

## Exterior workflow

### Build a static exterior

Choose **Exterior only**, click **Adapt Settings**, then **Generate**. Inspect the result with **Collision → Complex Collision**. Check recesses, narrow openings and the underside.

CCGen stores the generated mesh inside the original Static Mesh asset and assigns it to **Complex Collision Mesh**. There is no separate file to find in the Content Browser. Save the parent asset to keep the result.

This mode sets **Collision Complexity** to **Use Complex Collision As Simple** and removes existing simple shapes. A count of zero simple primitives is expected. Other physics bodies can collide with this surface, but the object itself cannot simulate physics in this mode.

### Convert an exterior to simple collision

1. Open the asset and select **Hybrid**.
2. If **Use current CCGen exterior mesh** appears, leave it checked to convert the stored surface. Uncheck it to rebuild the surface from LOD 0. Choose a rebuild if the source geometry has changed.
3. Run **Adapt Settings** again after changing the source. Review the limits and click **Generate**.
4. Inspect **Simple Collision**. Successful conversion replaces the old simple shapes, clears CCGen's exterior assignment and sets **Simple And Complex**.

Hybrid also works without a saved exterior. It builds an intermediate surface in memory. To keep both versions for comparison, duplicate the asset before conversion.

## Settings

The first dialog opens in **Hybrid** for a mesh without a saved CCGen exterior. A mesh with a saved CCGen exterior opens in **Exterior only**. The dialog can recall previous settings, and **Adapt Settings** updates fields for the selected source. Only **Generate** applies collision.

| Control | Initial value | Range | When to change it |
| --- | --- | --- | --- |
| Detail size (% of part or group) | 1% | 0.1–10% | Lower it to retain finer recesses. Raise it when small features create unnecessary shapes. |
| Max collision shapes | 64 | 1–512 | Increase it if the mesh cannot fit within the current budget. This is a ceiling. |
| Max vertices per hull | 96 | 8–256 | Increase it for rounded silhouettes. Lower it to simplify each hull. |
| Grid cells on longest axis | 160 | 64–192 | Increase it when the exterior closes a gap. A finer grid takes more work to build. |
| Target collision triangles | 4,096 | 64–32,768 | Raise the target when the exterior loses its contour during simplification. The final count can vary. |

**Simple Collision from LOD 0** exposes the first three controls. Enable **Merge nearby shapes and trim overlaps** to combine compatible neighbors, trim overlaps and fit raised rims with their walls. Leave it off where tiny gaps matter.

**Exterior only** exposes the two surface controls. **Hybrid** exposes both sets when building a new exterior. With a saved exterior selected, only the shape controls apply. Hybrid merges compatible shapes automatically.

## Examples

The demo contains five meshes in `Content/Meshes`. These comparisons use UE 5.9 Auto Convex defaults of 4 hulls, 16 vertices per hull and 100,000 precision. CCGen uses **Simple Collision from LOD 0 → Adapt Settings**, with merging enabled for **Icon_Base**.

| Mesh | UE Auto Convex | CCGen | What to inspect |
| --- | --- | --- | --- |
| Axis_Guide | 4 hulls | 25 boxes + 2 hulls | Space between the axes |
| ControlRig_Diamond_3mm | 4 hulls | 12 hulls | Open center and beam joints |
| ControlRig_Sphere_3mm | 4 hulls | 32 hulls | Gaps between curved bands |
| Icon_Base | 4 hulls | 73 hulls | Raised rim, rocks and tree trunks |
| EditorShaderBall | 1 hull | 55 hulls | Recess and base profile |

These examples compare shape coverage under different budgets. They do not measure runtime performance. More shapes and vertices can increase physics cost. Start with the simplest result that passes your gameplay tests, especially for frequently spawned props.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| CCGen is missing | Check the plugin is installed and enabled. Open a writable Static Mesh in edit mode. |
| Simulate Physics is unavailable | Check Collision Complexity, component mobility and physics collision settings. Convert an exterior with **Hybrid** if needed. |
| A custom Complex Collision Mesh is assigned | **Exterior only** protects a manually assigned mesh. Duplicate the asset and clear the slot on the copy if you want to replace it. |
| The shape budget is too low | Run **Adapt Settings** or raise **Max collision shapes** to at least the reported minimum. A budget failure leaves collision unchanged. |
| A thin part disappears | Check that it has thickness. Direct fitting can skip zero-thickness parts. For exterior generation, increase grid resolution or switch to direct fitting. |
| A hole is blocked | Disable merging in direct mode. For an exterior, rebuild at a higher grid resolution. Check the opening with the actual gameplay collision shape. |
| The exterior cannot be built | Check for valid source triangles and retry with a different grid resolution. For Hybrid, also try a different triangle target. |

## Support

CCGen is an editor-only C++ plugin targeting Windows 64-bit, macOS and Linux. Generated collision is stored on the Static Mesh asset. There is no CCGen runtime module.

[Dexied Games on Discord](https://discord.gg/mqV52Qf) · When reporting an issue, include the engine version, selected mode, settings and a screenshot of the collision overlay.
