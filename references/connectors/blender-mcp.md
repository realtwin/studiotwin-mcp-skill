# Connector: Blender MCP

**Asset import is released.** StudioTwin Remote MCP handles cloud operations.
The official Blender MCP and StudioTwin Blender addon handle local work. Shot
capture and packaging require a [build with Video Toolkit support](../blender-video.md).

## What it is

StudioTwin reaches Blender through four cooperating parts:

| Component | Responsibility |
| --- | --- |
| StudioTwin Remote MCP | Owns all StudioTwin cloud generation, uploads, cost estimates, jobs, asset resolution, and downloads. |
| Agent | Orchestrates the live tools and securely transfers files between the hosted service and the local machine. |
| Official Blender MCP | Provides read-only scene inspection (`get_scene_info`, `get_object_info` where exposed) and runs Python in the open Blender process through `execute_blender_code`. |
| StudioTwin Blender addon | Imports supported local files and, in Video Toolkit builds, captures and packages frames locally. |

The StudioTwin Blender addon is **not** an MCP server. It performs no network
requests, stores no API key, and does not manage generation jobs. It accepts
local files only. Remote MCP cannot read Blender's local paths,
so local generation inputs must first be uploaded and generated outputs must be
downloaded before the Blender import stage.

```text
User intent
  -> StudioTwin Remote MCP (upload / generate / poll / resolve / download)
  -> local downloaded files
  -> official Blender MCP (`execute_blender_code`)
  -> StudioTwin Blender addon importer
  -> Blender datablocks
```

Connection setup is canonical in [Remote MCP onboarding](../onboarding/remote-mcp.md).
Official Blender MCP and StudioTwin Blender addon installation are in
[Blender onboarding](../onboarding/blender.md). Remote MCP runtime and asset
lifecycle: [remote-mcp.md](remote-mcp.md).
If discovery, connection, download, or import fails, read the Blender sections
in [../troubleshooting.md](../troubleshooting.md).

## Capability groups (toolkits)

Stable orientation only — discover the live tools at runtime. These capability
families belong to StudioTwin Remote MCP; the Blender column describes what the
current addon importer can consume after the output is downloaded.

| Toolkit | What it does (image/text → asset) | Blender handling | Current StudioTwin docs (UE) |
| --- | --- | --- | --- |
| Motion | Human animation from text or trajectory; edit, stitch, and retarget | Import in progress; preserve and report generated outputs | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/motion-toolkit/ |
| Environment | HDR environment maps from text or image; upscale, outpaint, and derive worlds | Apply supported `.hdr` or `.png` environment outputs; select other outputs by their actual format | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/environment-toolkit/ |
| Mesh | 3D mesh from an image reference; cloud auto-rigging and retopology | Import supported `.glb` outputs (`blender-auto-rig` is a cloud rigging function, not a Blender addon importer) | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/mesh-toolkit/ |
| Material | PBR material from texture, image, or text references | Build a new unassigned material from supported PBR texture maps | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/material-toolkit/ |
| Audio | Sound effects and music from a text brief; instrumental music remix/accompaniment | Add supported audio outputs to the Blender sequencer | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/audio-toolkit/ |

The addon can [capture and package a shot](../blender-video.md) in Video Toolkit builds, but it has no video importer. Place generated video manually in the Video Sequence Editor; `import_audio` is not a video importer.

Generation, downloading, Blender import, material assignment, scene placement,
and rendering are separate stages. A request for one does not authorize the
others.

## Route by requested outcome

- **Setup only:** install and verify each component without starting a paid
  generation.
- **Generation only:** use StudioTwin Remote MCP; do not connect to or inspect Blender.
- **Import an existing StudioTwin asset:** resolve the asset, download the
  supported output files, then use Blender MCP to call the matching importer.
- **Generate and import:** complete and verify generation first, then download
  and import the supported result.
- **Capture and package a Blender shot:** use the [Blender Video Toolkit workflow](../blender-video.md). Connect Remote MCP only if continuing into cloud operations.
- **Ordinary Blender work:** this connector does not apply unless the request
  involves StudioTwin generation, StudioTwin assets, or Video Toolkit capture.

Motion and animation generation and download are available through Remote MCP.
StudioTwin Blender motion import is **in
progress**. Do not attempt or improvise it until the live addon exposes it.

## Start every Blender-affecting session

Before the first Blender change:

1. Confirm the official Blender MCP reaches the intended open, interactive
   Blender process (prefer read-only `get_scene_info` / `get_object_info` when
   exposed before running Python).
2. Inspect the current scene and relevant target objects or collections. Never
   assume the default empty scene.
3. Confirm `bpy.app.background` is false.
4. Discover the enabled StudioTwin addon module. Addon modules installed through
   Blender Extensions are commonly namespaced; do not assume that bare
   `import studiotwin` resolves the installed addon.
5. Confirm Blender and the agent share access to the target local file paths
   (verify both OS path format and host filesystem visibility — an absolute path
   on one host or container is not automatically readable by Blender on another).

Do not perform these Blender checks for a generation-only request.

## Security boundary

Official Blender MCP executes LLM-generated Python in Blender without guards.
Keep its Blender bridge loopback-only, never expose the bridge port to a network,
and avoid using it on a system or Blender session that can access sensitive data.
Treat every `execute_blender_code` call as arbitrary local code execution, review
its scope, and interpolate no untrusted text. Blender's upstream warning
recommends a virtual machine or a system without sensitive information:
https://www.blender.org/lab/mcp-server/.

## Operating workflow

1. **Discover the Remote MCP tools.** Read the live StudioTwin definitions for the
   requested generation, cost, upload, job-status, and asset-resolution
   operations. Do not copy generation names or schemas from this guide.
2. **Prepare inputs.** Classify each supplied value as a scalar, local file or
   attachment, existing StudioTwin asset, or external URL. Never pass a local
   path to Remote MCP. Upload local inputs through the live upload lifecycle
   and use the asset reference form required by the target generation schema.
   Keep the upload-session UUID separate from the completed asset UUID. When the
   live schema requires an owned-asset reference, use its canonical
   `vpc::assets/<asset-uuid>` form; do not substitute a presigned URL, session
   UUID, or asset object (use an `s3://` URI only when a live schema explicitly
   accepts it).
3. **Estimate and authorize.** Use the live cost information or estimation
   capability before a credit-consuming call. When an estimator accepts a
   `functionName`, pass the hyphenated platform operation identifier (for
   example `ltx25-video`, `music-remix`, `tripo-retopology`), not a snake-case
   or prefixed MCP wrapper name — even when a tool's description omits the
   hyphenated string. Estimates run without real asset inputs are provisional
   and do not validate inputs; re-estimate with the real payload when possible,
   and never substitute provider-credit figures from schema prose for the
   StudioTwin wallet estimate. Generation authorization does not authorize
   Blender changes.
4. **Generate once.** Submit once and preserve every returned identifier. Label
   the submission `jobId` separately from any status, generation, or output
   `uuid`. Poll the existing job until the live response reports a terminal
   state; do not hard-code only `COMPLETE` or another spelling. Follow
   [../operations.md](../operations.md).
5. **Resolve and download.** Enumerate and preserve every distinct job output.
   Use the returned link for an authorized transfer and follow the
   [download guidance](../operations.md#downloading-remote-outputs).
   Store files at persistent absolute paths visible to Blender; its importers
   accept local file paths, not remote URLs or cloud URIs.
6. **Select the importer.** Choose from the actual output format and meaning,
   not merely the generation operation's name. Import only when the user's
   request includes a Blender scene change.
7. **Call one importer.** Use the official Blender MCP
   `execute_blender_code` tool, discover the enabled addon namespace, and
   invoke exactly one StudioTwin importer in that call. Assign its
   JSON-serializable return value to the global `result` variable.
8. **Verify structurally.** Read the importer result and confirm the returned
   Blender datablocks exist. Render or perform visual inspection only when the
   user requested it.
9. **Report.** Include the job id when applicable, downloaded file paths,
   importer used, created or changed datablocks, warnings, unsupported outputs,
   and whether the Blender scene now has unsaved changes.

Never repeat paid generation merely because download or Blender import failed.
Resolve the existing asset again for an expired URL, or retry only the local
import after correcting the specific failure.

## StudioTwin importer contract

| Function | Accepted local input | Effect |
| --- | --- | --- |
| `apply_environment_map(filepath)` | `.hdr`, `.png` | Reuses or creates the active World, applies the environment, and switches open 3D viewports to Rendered shading. |
| `import_model(filepath)` | `.glb` | Imports the GLB and returns importer-reported object and mesh entries; verify actual object data-block names separately. |
| `import_material(map_paths, name=None, displacement_scale=0.1)` | `.hdr`, `.jpeg`, `.jpg`, `.png`, `.tif`, `.tiff` texture maps | Creates a new, unassigned Blender material. |
| `import_audio(filepath, frame_start=None, channel=None, name=None)` | `.aif`, `.aiff`, `.flac`, `.mp3`, `.ogg`, `.wav` | Adds a sound strip to the current scene's sequencer. |

Material map keys are exactly `albedo`, `heightmap`, `normals`, `roughness`,
and `metalness`. Remote material generation uses different output role names —
map `basecolor` → `albedo`, `normal` → `normals`, and `height` → `heightmap`
(`roughness` and `metalness` stay unchanged), and request a Blender-supported
format such as `png` (avoid `webp`, which `import_material` rejects). Omit
unavailable maps and do not silently substitute other names.

Import the enabled addon module before the operation:

```python
import bpy
import importlib

module_name = next(
    (
        addon.module
        for addon in bpy.context.preferences.addons
        if getattr(addon, "module", None)
        and (
            addon.module == "studiotwin"
            or addon.module.endswith(".studiotwin")
        )
    ),
    None,
)
if module_name is None:
    raise RuntimeError("The StudioTwin Blender addon is not enabled")

studiotwin = importlib.import_module(module_name)
```

Append exactly one importer call and assign its return value to `result`. Escape
file paths and user-provided names as data; never interpolate untrusted text as
executable Python. Treat importer-reported object and mesh entries as hints:
re-query the created object and its `obj.data.name` before reporting actual
datablock names.

## Action boundary

Importing authorizes the documented effects of the selected importer. It does
not authorize moving or scaling objects, assigning a newly created material,
changing the camera, saving the `.blend`, rendering, creating derivatives, or
making unrelated scene or UI changes. Perform only read-only structural checks
after import unless the user requested additional work.

The environment importer itself switches open 3D viewports to Rendered shading;
report that side effect. Do not make further viewport changes without an
explicit request.

Never expose StudioTwin API keys (`st_...`), account credentials, or upload
secrets such as presigned POST policy/signature fields.

## Authorities

- Official Blender MCP project: https://projects.blender.org/lab/blender_mcp
- Official Blender MCP guide: https://www.blender.org/lab/mcp-server/
- Blender extension management: https://docs.blender.org/manual/en/latest/editors/preferences/extensions.html
