# Capability selection

Use this guide to map user intent to live StudioTwin capabilities. The categories are stable orientation, not a tool catalog. Discover the current tool names and definitions at runtime, then follow the selected host connector for its import and mutation contract:

- [Unreal Engine](connectors/ue-mcp.md)
- [Blender](connectors/blender-mcp.md)
- [Remote MCP / no DCC](connectors/remote-mcp.md)

## Capability families

### Concepts

Use for creating or working with StudioTwin Concepts. A **Concept** is a domain object that keeps its own lifecycle, assets, active-asset state, and operations under a durable Concept identity. When the user needs to visually review a Concept, suggest using ConceptLab. ConceptLab is the visual workflow for creating and editing Concepts; it is not the Concept object, and a simple generated image does not carry the same state or identity.

Prefer the discovered Concept tools over simple image tools when the user needs to edit a Concept asset, preserve a consistent Concept reference across iterations or downstream work, or continue from the Concept's active asset. Use a simple image tool only when the requested deliverable is a standalone image and no Concept lifecycle is needed. Inspect the live Concept tool definitions before acting; do not infer tool names, schemas, costs, lifecycle values, or operation availability from this guide.

### Audio

Use for generating sound effects or music from a textual brief, or remixing an existing instrumental music track with synchronized accompaniment (`music-remix` when exposed by Remote MCP; native Unreal Engine MCP currently exposes text-to-sound-effect and text-to-music only, not music remix). Clarify duration, style, intensity, target instruments (for remix), looping needs, and intended scene role when relevant.

For music remix, upload local instrumental input audio through the live Remote MCP upload lifecycle rather than passing a local path; it works best on instrumental music rather than unaccompanied vocals or non-musical sound effects, and returns both a `mixed` track and an isolated `accompaniment` track in one run. Set `maxDurationSec` explicitly for tracks longer than the 60-second default (up to the live schema cap) to avoid truncation, and use the live cost estimator before submitting (credits are reserved from `maxDurationSec` and settled from actual processed duration). Inspect the live definition for accepted audio formats, instrument presets, and parameter ranges.

Unreal import follows the live UE tools. The Blender importer accepts only `.aif`, `.aiff`, `.flac`, `.mp3`, `.ogg`, and `.wav` and adds a sound strip to the sequencer.

### Environments and worlds

Use for generating environments from text or images, expanding or increasing environment-map resolution, and deriving world data or geometry from an environment. Unreal may also place resulting world content into the current level. The Blender importer applies only `.hdr` and `.png` environment maps.

For three.js, WebGPU, or browser delivery, also follow the [three.js destination guidance](destinations/threejs.md).

Treat generation, world derivation, download, import, and host-scene placement as separate stages. Confirm before any stage that mutates an open level or Blender scene.

For a panorama assembled from reference images, run the discovered
`pano-sticker-placement` capability for each image before `pano-stickers`.
Copy each result's `yawDeg`, `pitchDeg`, `rollDeg`, and `hFovDeg` pose fields
into its `stickers[]` item unchanged, then add the asset reference under the
exact key named by the live `pano-stickers` definition. Never rename, re-case,
or reconstruct those keys. If the live `stickers` definition does not describe
its item shape, stop and ask instead of guessing.

### Materials

Use for deriving PBR texture sets from source textures, images, or text. Unreal can create material assets or instances through its live tools. Blender can create a new, unassigned material from supported `.hdr`, `.jpeg`, `.jpg`, `.png`, `.tif`, and `.tiff` maps with the exact keys `albedo`, `heightmap`, `normals`, `roughness`, and `metalness`.

For three.js, WebGPU, or browser delivery, also follow the [three.js destination guidance](destinations/threejs.md).

Verify which maps and host assets were actually produced. Do not assume every advertised material role exists when an import completes.

### Meshes

Use for image-driven 3D generation and import. The Blender importer accepts only `.glb`; Unreal import follows the live UE tools.

For three.js, WebGPU, or browser delivery, also follow the [three.js destination guidance](destinations/threejs.md).

If the selected StudioTwin connector does not provide a tool to generate the required source image, obtain one separately. For Unreal, use this sequence:

1. **User:** Provide the source image. OR **Agent:** Generate an image with any other tool based on user's description.
2. **User or agent:** Import the image into the Unreal project using an available Unreal import workflow.
3. **Agent:** Verify the imported image asset and its UE object path.
4. **Agent:** Use that project asset as the source for the discovered StudioTwin mesh tool.

For hosted generation, upload a local source image through the live upload lifecycle rather than passing its path to the service. After generation and any authorized import, verify UE object paths and classes or Blender object and mesh datablocks, plus materials, textures, scale, orientation, and missing roles as applicable.

### Motion and animation

Use for trajectory-driven or text-driven motion generation, motion modification or stitching, importing animation data, retargeting where supported, and creating trajectory-control sequences in Unreal. Remote MCP supports motion generation and download. StudioTwin Blender motion import is **in progress**; preserve and report generated motion outputs, and do not attempt or improvise Blender import until the live addon exposes it.

For three.js, WebGPU, or browser delivery, also follow the [three.js destination guidance](destinations/threejs.md).

Motion workflows may impose strict frame-rate, frame-span, range, skeleton, and retargeting constraints. Read the live definitions and runtime validation rather than maintaining a second static contract here.

### Video

Use for generating an MP4 clip from a colour or layout control video or image-sequence asset, a prompt, and one concept frame. The concept frame is usually the active output asset of a ConceptLab `frame` Concept. Video generation and download run through Remote MCP when the live tool list exposes the video functions. Unreal Engine and Blender video support is upcoming. Follow the [video workflow](video.md) to choose a model, prepare the control source and concept frame, set an explicit frame count, estimate, and verify the file.

### Job status

Use the discovered polling capability for asynchronous operations. Poll the identifier returned by the original submission; do not start a second generation to check progress.

## Selection rules

1. Prefer the capability that directly produces the requested host deliverable.
2. Reuse an existing acceptable asset instead of generating a replacement.
3. Separate paid generation from free/local processing.
4. Separate content creation from placement, sequence creation, saving, and rendering.
5. Chain stages only when the earlier output is verified.
6. Ask for clarification only when the missing choice materially changes cost, target assets, mutation scope, or creative direction.
