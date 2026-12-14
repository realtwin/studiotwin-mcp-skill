# Capability selection

Use this guide to map user intent to live StudioTwin capabilities. The categories are stable orientation, not a tool catalog. Discover the current tool names and definitions at runtime, then follow the selected host connector for its import and mutation contract:

- [Unreal Engine](connectors/ue-mcp.md)
- [Blender](connectors/blender-mcp.md)
- [Remote MCP / no DCC](connectors/remote-mcp.md)

## Capability families

### Concepts

Use for creating or working with StudioTwin Concepts. A **Concept** is a domain object that keeps its own lifecycle, assets, active-asset state, and operations under a durable Concept identity. When the user needs to visually review a Concept, suggest using ConceptLab. ConceptLab is the visual workflow for creating and editing Concepts; it is not the Concept object, and a simple generated image does not carry the same state or identity.

Prefer the discovered Concept tools over simple image tools when the user needs to edit a Concept asset, preserve a consistent Concept reference across iterations or downstream work, or continue from the Concept's active asset. Use a simple image tool only when the requested deliverable is a standalone image and no Concept lifecycle is needed. Inspect the live Concept tool definitions before acting; do not infer tool names, schemas, costs, lifecycle values, or operation availability from this guide. Connector contracts differ by host (for example, Remote MCP supports atomic `create_and_generate` for `frame` Concepts, whereas native Unreal MCP requires separate draft creation, attachment, binding, and specialized generation).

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

Use for image-driven 3D generation, auto-rigging, retopology, and import. The Blender importer accepts only `.glb`; Unreal import follows the live UE tools.

For three.js, WebGPU, or browser delivery, also follow the [three.js destination guidance](destinations/threejs.md).

If the selected StudioTwin connector does not provide a tool to generate the required source image, obtain one separately. Never pass a raw local file path directly to a generation tool:

- **Unreal Engine (native UE MCP):** upload a local `.png`/`.jpg` directly via the shared `UploadAsset` tool (`sourceType: "ExternalFile"`) — or an existing `UTexture2D` via `sourceType: "UnrealAsset"` — poll with `PollStudioTwinMcpJob`, and pass the returned `assetId` as `studioTwinAssetId` to the discovered mesh tool. Importing a local PNG into the Unreal project first is not required.
- **Remote MCP / Blender:** upload the local source image through the live upload lifecycle and pass the required asset reference form.

Where the connected surface exposes auto-rigging or retopology (`AutoRig`, `Retopology`, `LoadAutoRiggedMesh` on UE MCP; `blender-auto-rig`, `tripo-auto-rig`, `tripo-retopology`, `tripo-rig-check` on Remote MCP), inspect the live definitions for supported input formats, pose expectations, and face-limit ranges. Treat 0-credit checks such as `tripo-rig-check` as asynchronous job submissions rather than read-only discovery, and always use the live StudioTwin cost estimator rather than provider-credit figures mentioned in schema prose. Note that `blender-auto-rig` is a cloud rigging function, not a StudioTwin Blender addon importer.

After generation and any authorized import, verify UE object paths and classes or Blender object and mesh datablocks, plus materials, textures, scale, orientation, topology, and missing roles as applicable.

### Motion and animation

Use for trajectory-driven or text-driven motion generation, motion modification or stitching, importing animation data, retargeting where supported, and creating trajectory-control sequences in Unreal. Remote MCP supports motion generation and download. StudioTwin Blender motion import is **in progress**; preserve and report generated motion outputs, and do not attempt or improvise Blender import until the live addon exposes it.

For three.js, WebGPU, or browser delivery, also follow the [three.js destination guidance](destinations/threejs.md).

Motion workflows may impose strict frame-rate, frame-span, range, skeleton, and retargeting constraints. Read the live definitions and runtime validation rather than maintaining a second static contract here.

### Video

Use for generating an MP4 clip from a colour or layout control source, a prompt, and one concept frame (usually the active output asset of a ConceptLab `frame` Concept):

- **Unreal Engine (native UE MCP):** when the connected UE 5.8+ Editor exposes Video Toolkit, follow the [Unreal Engine Video Toolkit workflow](ue-video.md) to capture a Sequencer shot, restyle a Frame, generate and import the MP4, and optionally place it in Sequencer.
- **Remote MCP (cloud / editor-free):** when the connected Remote MCP surface exposes the video functions, follow the [video workflow](video.md) to choose a model, prepare the control source and concept frame, set an explicit frame count, estimate, and verify the downloaded MP4. Remote MCP cannot capture from or place media in an open Sequencer.
- **Blender:** use the [Blender Video Toolkit workflow](blender-video.md) to capture and package a shot when the installed addon exposes capture support. Remote MCP handles optional upload and generation; the Blender addon does not automatically import or place the MP4.

### Job status

Use the discovered polling capability for asynchronous operations. Poll the identifier returned by the original submission; do not start a second generation to check progress.

## Selection rules

1. Prefer the capability that directly produces the requested host deliverable.
2. Reuse an existing acceptable asset instead of generating a replacement.
3. Separate paid generation from free/local processing.
4. Separate content creation from placement, sequence creation, saving, and rendering.
5. Chain stages only when the earlier output is verified.
6. Ask for clarification only when the missing choice materially changes cost, target assets, mutation scope, or creative direction.
