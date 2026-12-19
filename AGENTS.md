# How To Build 2D Path Engine

HarmonyOS smart watch codelab that walks through seven ArkGraphics2D `drawing` modules on one editable closed path: PathEffect (dash, corner, sketch, compose chips plus an ArcSlider), PathIterator (anchor and control point overlay), Matrix (rotation from the ArcSlider), Region (right-half tint and clip), RectUtils (anchor hit rectangles while dragging), SamplingOptions (nearest vs linear on the two halves of a procedural bitmap) and Lattice (a 30×30 frame stretched with fixed corners). A red head cursor runs along the path on a `displaySync` frame loop. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page; drawing in a custom `RenderNode` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkGraphics 2D (`drawing`, `common2D`, `displaySync`), ArkUI (`FrameNode`, `NodeController`, `RenderNode`, `ArcSlider`), Image Kit (`image.PixelMap`) |
| Permissions | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; stacks the canvas, the ArcSlider (steps 1 and 3 only) and the control panel |
| `entry/src/main/ets/components/PathLabCanvas.ets` | `NodeContainer` with `PathLabNodeController`, pan gesture for anchor drag (inverse-rotated, hit test with `RectUtils.contains`), `displaySync` loop for the head cursor, bitmap release |
| `entry/src/main/ets/components/ControlPanel.ets` | Step pager, effect chips, `PathLabArcSlider` (right edge) |
| `entry/src/main/ets/render/PathLabRenderNode.ets` | `draw()`: density scale, step background, rotation, region clip, stroke, iterator dots, hit rects, head cursor |
| `entry/src/main/ets/render/RenderCache.ets` | Cached pens (keyed by effect parameters), brushes, sampling options, rotation matrix, regions |
| `entry/src/main/ets/services/` | `DrawingService` (pen, brush, PathEffect factories), `MatrixController` (rotation, inverse mapping), `RegionHelper` |
| `entry/src/main/ets/utils/` | `PathFactory` (Catmull-Rom cubics through the anchors), `PathCache` (memoized path and length), `TraceBitmap`, `LatticeFrame` |
| `entry/src/main/ets/model/` | `LessonStep` (7 steps, pager helpers), `EffectMode`, `@Observed PathLabState` |
| `entry/src/main/ets/constants/PathLabConfig.ets` | Canvas size (160 vp), colors, parameter ranges, default anchors |

## How the canvas works

- All geometry is in vp; `PathLabRenderNode.draw` scales the canvas by `vp2px(1)` once. The right-half clip is built in px because `clipRegion` is applied after the scale.
- State changes do not rebuild the canvas: the gesture and frame handlers mutate `PathLabState` and call `controller.invalidate()`.
- `PathLabState.updateAnchor` replaces the `anchors` array; `PathCache` and `RenderCache` use the array reference as their cache key, so keep that copy-on-write.
- `aboutToDisappear` stops `displaySync` and releases both PixelMaps; keep that when adding resources.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
