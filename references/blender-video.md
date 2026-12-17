# Blender Video Toolkit workflow

Use this workflow to capture an open Blender shot as RGB PNGs with optional aligned depth and package it as a StudioTwin image sequence. It requires a StudioTwin Blender addon build that exposes capture support. A build that only exposes importers is still valid for [asset import](connectors/blender-mcp.md).

## Verify the local capability

Follow [Blender setup](onboarding/blender.md) and the [interactive-session and bridge safety checks](connectors/blender-mcp.md#start-every-blender-affecting-session). Through the official Blender MCP's `execute_blender_code`, resolve the enabled StudioTwin addon module and check that `preview_capture`, `capture_image_sequence`, `get_capture_status`, `cancel_capture`, and `prepare_image_sequence` are callable. They are addon Python functions, not standalone MCP tools. If any are missing, report that this build does not provide the required workflow. Do not start a second Blender process or improvise a replacement capture script.

Local capture and packaging require no StudioTwin account, API key, or Remote MCP connection. If the user also wants video generation, inspect the chosen [Remote MCP video model and settings](video.md#2-choose-the-model) before rendering to avoid a capture that does not fit the requested output.

## Preview, capture, and package

1. **Preview.** Obtain the scene, camera, inclusive frame range, frame step, and whether depth is needed. Use interactive Blender 5.1 or 5.2 with EEVEE or Cycles. Use image output such as PNG or JPEG: on affected builds, FFmpeg video or multilayer EXR can return a ready preview but fail when capture selects PNG. Do not change the user's scene settings without permission. For depth, use one enabled view layer and turn off motion blur and camera depth of field. Call `preview_capture` and verify the actual dimensions, sampled frame rate, frame count, and passes. A ready preview does not qualify a cloud model.
2. **Capture.** With the user's authorization to render, call `capture_image_sequence` with the shot settings, a capture name, and a writable absolute local output root. Keep the scene unchanged while capturing. Save the returned capture ID and directory, then poll `get_capture_status` for that ID. Poll the same job rather than starting another. Wait for `state: complete` even if all frames appear rendered; depth normalization can still be running. Stop on `error` or `cancelled` and report the result. If the user asks to stop, call `cancel_capture` and poll until terminal; the current frame may finish first. Capture does not save the `.blend`.
3. **Package.** Call `prepare_image_sequence` with the completed capture directory. Require `status: ready` and verify the returned `archivePath` and `offsetsPath` exist and are readable. Keep the TAR and offset index together; do not edit or rebuild either independently. For a local-only request, stop here and report the capture ID, paths, passes, frame count, dimensions, and frame rate.

## Optional cloud handoff

If the user authorizes upload, confirm the connected Remote MCP exposes image-sequence upload and the selected workflow accepts the capture. Use the [canonical upload flow](connectors/remote-mcp.md#workflow): transfer the TAR, then pass the index's ordered `entries` at completion. Do not upload the JSON as a second asset. Verify the completed asset type is `image_sequence`, keep its asset ID separate from the upload-session ID, and use the completed asset reference as `controlSequence` in the [video workflow](video.md). Local TAR validation does not establish cloud acceptance or depth-model compatibility.

Estimate and obtain authorization before submitting paid generation. Upload, generation, download, and any Blender scene changes are separate stages. The Blender addon does not automatically import or place the generated MP4.
