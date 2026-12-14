# Unreal Engine Video Toolkit workflow

Use the native Video Toolkit to capture a Sequencer shot, restyle its control frame, generate an MP4, and import it into Unreal Editor. Place it back in Sequencer only if requested. For cloud video generation without an open Editor, use the [Remote MCP video workflow](video.md).

## Before you start

- Connect to the intended project through [Unreal Engine MCP](connectors/ue-mcp.md). Use Unreal Engine 5.8 or newer and a matching StudioTwin plugin build that exposes the required tools. Remote MCP cannot capture from or place media in the open Sequencer.
- Follow the [operating policy](../SKILL.md#operating-policy). Capture, upload, paid Frame and video generation, import, placement, and saving have separate effects. Confirm the scope before acting; approval for one stage does not approve the next.

## 1. Discover live tools first

Use the discovery tools offered by the connected Editor. Before acting, confirm the tools needed for every requested stage and its prerequisites. For the full workflow, check Video Toolkit, shared upload and polling, and Frame Concept tools. If a required tool is missing, report which stage is blocked before starting; do not substitute another connector or silently run a partial workflow.

Tool names below help you identify the right operation. Use the live definitions for the exact invocation, argument names, enum values, defaults, and results. If the live definitions differ, see [troubleshooting](troubleshooting.md#a-tool-differs-from-this-guide).

## 2. Capture the Sequencer shot locally

After discovery, confirm that the intended map is open and the focused Level Sequence has the target Camera Cut and a valid camera binding. If not, ask the user to open the map or focus the sequence before continuing. Use the exact object path of that Level Sequence; focus changes are not followed implicitly.

1. **Choose capture settings.** Use `GetVideoCaptureProfiles` to find the supported profile, resolution, and frame rate.
2. **Check the control marker.** Verify whether a StudioTwin marker already exists in the sequence and whether it is inside the intended cut. If you cannot verify that state, stop and ask the user to confirm it. Keep a marker already inside the cut. Use `SetVideoControlFrame` to add a missing marker only with approval, or replace a marker outside the cut only with explicit permission to replace it. Use sequence ticks, not a capture-frame index.
3. **Preview first.** Run `CaptureVideoShotLocally` in dry-run mode. Check the effective settings, shot bounds, and control frame. Dry run does not render or write files. Resolve any blockers before capture; the tool does not repair cuts or change sequence settings.
4. **Capture and verify.** When the preview says the shot can be captured, run capture with the same settings. The Editor blocks while rendering locally. Poll the returned job ID with `PollStudioTwinMcpJob` and proceed only after success. Keep the exact Capture object path (`captureAssetPath`) and local control PNG path (`controlImagePath`). Capture creates local outputs only; it does not upload them.

## 3. Upload the sequence and control still separately

1. **Upload the image sequence.** In `UploadAsset`, choose the source type for an Unreal asset and pass the exact Capture object path, not a file path. Poll with `PollStudioTwinMcpJob`. Verify that the returned sequence asset ID is saved and linked to this Capture; use `GetVideoCaptureDetails` to check the link if needed. Do not continue on a remote upload alone.
2. **Recover a failed save or link without sending the media again.** If the remote upload returned an asset ID but the local link was not saved, retry with the same Capture object path. If the Capture has unsaved changes, ask the user to use **Retry Save/Link** in Unreal Editor rather than saving those changes without permission.
3. **Upload the control still.** In a separate `UploadAsset` call, choose the source type for an external image file and pass the absolute PNG path from capture. Poll that job and keep the returned image asset ID separate from the image-sequence asset ID.

## 4. Create and generate a Frame Concept

In Unreal Engine MCP, use the dedicated Frame workflow. Do not use `CreateAndGenerateConcept` for a Frame, even if discovery lists it as a Concept type.

1. **Create a draft and attach the control still.** Use `CreateConcept` to create a Frame draft and `AttachAsset` to attach the separately uploaded still. Attachment alone does not set the Frame input.
2. **Bind the layout input.** Read the current Frame revision with `GetConcept` and use `SetFramePrevis` to bind the attachment to that revision. Read back the binding and updated revision before generating. If a response is unclear, check the Concept before retrying.
3. **Generate the Frame.** Use `GenerateFrameConcept` with the verified input revision, a prompt, and an explicit canvas size. Use the capture dimensions if supported for Frame generation; otherwise choose a supported size with the same aspect ratio (for example, `1792×1024` for an `896×512` still). Get explicit spend approval before submitting. If no estimate is available, say the cost is unknown before asking. Retain the submitted operation's job ID.
4. **Verify the Frame from this run.** Poll with `GetConceptStatus`, not the shared job poller, and check that it reports success for the submitted job. Use `GetConcept` to match the active generated image's operation to that job. Pass the matched image's asset ID to video generation, not the uploaded still's ID or the Concept ID. Stop if the run failed, was cancelled, or its output cannot be verified.

Video Elements produces a separate still reference sheet. It is not an input to native video generation.

## 5. Generate video, import, and place in Sequencer

### Generate video (paid)

1. Get explicit approval for video generation, even if the Frame run was approved. If no estimate is available, say the cost is unknown before asking. Ask separately before replacing an unimported result.
2. Submit `GenerateVideo` with the exact Capture object path, its verified linked image-sequence asset ID, the verified Frame output asset ID, a prompt, and the matching capture profile. Use the live approval fields.
3. Poll the returned generation job ID with `PollStudioTwinMcpJob`. On success, keep the returned `videoResultId` for import and placement; do not substitute a polling or cloud job ID. Generation does not import or place the result.

### Import the retained result (non-paid)

1. Call `ImportVideoResult` with the same Capture object path and `videoResultId`. Poll the separate import job and verify the MP4 and expected Unreal media assets.
2. If download or import fails, retry import with the same Capture path and result ID. Do not rerun paid generation.
3. Complete import and any requested placement before restarting Unreal Editor or replacing the retained result. The result ID will no longer work after either action.

### Place in the originating Sequencer shot (explicit mutation)

1. Confirm the named result is imported, the original map is already open, and the user explicitly approved placement. The tool does not switch maps. Older captures without the original shot context require manual placement.
2. Call `PlaceImportedVideo` with the same Capture object path and `videoResultId`, then verify the track and section in the original Level Sequence. Placement does not save the sequence; report it as unsaved unless a separate save was authorized and verified.

Report which stages completed, where to find the deliverable, any Sequencer changes, and what remains unsaved or unverified. Include identifiers needed to locate or recover the result, not a dump of every intermediate ID.
