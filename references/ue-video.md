# Unreal Engine Video Toolkit workflow

**Status: guidance.** This page sequences the native Unreal Engine Video Toolkit workflow through [Unreal Engine MCP](connectors/ue-mcp.md): discover the live tools, capture a focused Sequencer Camera Cut locally, upload the capture and control still separately, restyle a Frame Concept, generate video after spend approval, import the MP4, and optionally place it back in Sequencer. The operating policy in [`SKILL.md`](../SKILL.md) and the lifecycle rules in [operations](operations.md) still apply.

Live MCP tool definitions are the authority for exact tool names, parameters, enum values, defaults, costs, and limits. Discover and inspect the live definitions before every session and before calling any tool. If a live definition differs from this page, follow the live definition and see [troubleshooting](troubleshooting.md#a-tool-differs-from-this-guide).

## Connector boundary and prerequisites

- **Native Unreal Editor MCP only.** This workflow runs inside the intended Unreal Editor through Epic's Unreal MCP plugin (`ModelContextProtocol`), normally at `http://127.0.0.1:8000/mcp`.
- **Separate from Remote MCP.** [StudioTwin Remote MCP](connectors/remote-mcp.md) cannot capture from Sequencer, upload a StudioTwin Capture object, import media assets into Unreal, or place media tracks in the open Sequencer. For editor-free cloud video generation, use [references/video.md](video.md).
- **Version and build requirements.** Requires **Unreal Engine 5.8 or newer** and a matching **StudioTwin UE plugin build that exposes the Video Toolkit toolset**. Do not assume every `3.0.0+` build includes Video Toolkit; confirm through live tool discovery first.
- **Editor state.** Keep the intended project, map, and Level Sequence open in Unreal Editor. The focused sequence must contain an authored Camera Cut with a valid camera binding and a StudioTwin control marker.
- **Explicit stage gates.** Local capture, remote upload, Frame Concept generation, paid video generation, media import, and Sequencer placement are separate stages. Authorization for one stage does not authorize the next.

## 1. Discover live tools first

Before taking any action, discover the live toolsets exposed by the connected Editor and read the schemas for:

- **Video Toolkit** (`GetVideoCaptureProfiles`, `SetVideoControlFrame`, `CaptureVideoShotLocally`, `GetVideoCaptureDetails`, `GenerateVideo`, `ImportVideoResult`, `PlaceImportedVideo`);
- **ConceptLab** (`CreateConcept`, `AttachAsset`, `ReferenceConceptAsset`, `SetFramePrevis`, `GenerateFrameConcept`, `GetConcept`, `GetConceptStatus`, and separate Video Elements tools);
- **Shared upload and polling** (`UploadAsset`, `PollStudioTwinMcpJob`).

If the Video Toolkit tools are not advertised, stop and report that the connected Editor build does not expose them. Do not improvise Sequencer capture or placement through another connector.

## 2. Capture the Sequencer shot locally

Work against the **focused Level Sequence** using its exact Unreal object path. Focus changes are not followed implicitly.

1. **Discover capture presets.** Call `GetVideoCaptureProfiles` (read-only; no settings changes or network calls) to read valid `Profile` (`Model25` or `Depth23`), exact `Resolution` preset names (`Fixed` for `Depth23`), and integer `Fps` presets.
2. **Set the control marker if needed.** If the focused sequence does not yet have a StudioTwin control marker inside the target Camera Cut, call `SetVideoControlFrame` with the exact focused `SequencePath` and `TickFrame` (in sequence ticks, not a capture-frame index). `ReplaceExisting` defaults to `false`; do not replace existing StudioTwin control markers without explicit permission.
3. **Preview with `DryRun=true` first.** Call `CaptureVideoShotLocally` with `SequencePath`, `Profile`, `Resolution`, `Fps`, and `DryRun=true`. Inspect the returned settings, cut bounds, `frameCount`, `controlFrameIndex`, and any `blocker`. Dry run does not render, write files, or create a job. Do not expect MCP to repair a Camera Cut or modify sequence settings — resolve reported blockers first.
4. **Run local capture.** Only when dry run reports `canCapture: true`, call `CaptureVideoShotLocally` with `DryRun=false`. Capture blocks the Editor while rendering locally and returns a job ID. Poll it with `PollStudioTwinMcpJob` until terminal.
5. **Preserve the outputs.** Record `captureAssetPath` (exact StudioTwin Capture object path) and `controlImagePath` (absolute local PNG path). Local capture creates disk files and the Capture asset; it **does not upload or generate anything**.

Use `GetVideoCaptureDetails` (read-only) at any point to inspect capture metadata, manifest validity, persisted `sequenceAssetId`, local artifact availability, or specific frame paths without writing or resizing files.

## 3. Upload the sequence and control still separately

Use the shared `UploadAsset` tool for both inputs and poll each returned job ID with `PollStudioTwinMcpJob`.

### Image sequence (StudioTwin Capture)

1. Call `UploadAsset` with `SourceType=UnrealAsset` and `Source=<captureAssetPath>`.
2. **Do not pass the local `.tar` file or entry offsets.** The plugin validates the Capture manifest and handles sequence packaging and upload from the Capture object.
3. On completion, inspect `assetId`, `captureId`, `associationPersisted`, `localAssetSaved`, and `localError`, and confirm the sequence `assetId` is saved and linked on the Capture asset (check with `GetVideoCaptureDetails` if needed) before generating video.
4. **Recover save/link without re-uploading.** If the remote upload succeeded (`assetId` returned) but local persistence failed or needs verification, retry `UploadAsset(SourceType=UnrealAsset, Source=<captureAssetPath>)` with the exact same object path to recover the known remote ID without uploading again. If the capture package is already dirty, MCP does not auto-save it — ask the user to run the native **Retry Save/Link** action in Unreal Editor (or save/link cleanly) before continuing.

### Control frame still (for Frame restyling)

1. Call `UploadAsset` separately with `SourceType=ExternalFile` and `Source=<controlImagePath>` (absolute local `.png` or `.jpg` path).
2. Poll with `PollStudioTwinMcpJob` and keep this uploaded image `assetId` separate from the sequence asset UUID.

## 4. Create and generate a Frame Concept

Frame Concepts use explicit draft creation, attachment, revisioned binding, and specialized generation — do not use `CreateAndGenerateConcept` for `Frame` or `VideoElements`.

1. **Create a Frame draft.** Call `CreateConcept` with a name and `ConceptType=Frame`. Record the `ConceptId`.
2. **Attach the control still.** Call `AttachAsset(ConceptId, <uploadedControlImageAssetId>)`. Attaching alone does not bind or activate the image. (To reuse an image from another Concept instead, call `ReferenceConceptAsset` and use the returned independent destination `assetId`.)
3. **Bind the layout input (`SetFramePrevis`).** Read the Concept with `GetConcept` to confirm `metadata.frame.revision` (initially `0`), then call `SetFramePrevis(ConceptId, AssetId, ExpectedRevision)`. If an update response is unconfirmed, read `GetConcept` before retrying.
4. **Read back the updated revision.** Call `GetConcept` again and note the current `metadata.frame.revision` for generation.
5. **Choose a supported output canvas.** Pass explicit positive `Width` and `Height` to `GenerateFrameConcept` (no implicit resize, crop, or conversion). Match the video aspect ratio closely:
   - For `Model25` captures, use the capture dimensions when supported by Frame canvas rules.
   - For `Depth23` captures, `896×512` is below the Frame minimum area, so choose a supported same-aspect canvas such as `1792×1024`. (Preparing an optional upscaled seed copy for LTX 2.3 remains a separate native UI action; MCP never creates it.)
6. **Generate after spend approval.** After explicit credit-spend approval (`ConfirmPaid=true`), call `GenerateFrameConcept` with `ConceptId`, current `InputRevision`, nonempty `Prompt`, `Width`, `Height`, `Layout` (`Clay`, `Previs`, or `Photo`), `Quality` (`Low`, `Medium`, or `High`), `Model` (`Sunburst` or `Flare`), and `ConfirmPaid=true`.
7. **Poll and read back the generated Frame asset UUID.** Poll Concept operations with `GetConceptStatus` (not `PollStudioTwinMcpJob`) until terminal (`done`, `failed`, or `cancelled`). Then call `GetConcept` and read the **generated Frame image's asset UUID** (the active output asset). Use that generated asset UUID for video generation — **not** the uploaded control PNG UUID and **not** the Concept UUID.

**Video Elements boundary.** Video Elements (`CreateConcept` with `ConceptType=VideoElements`, `SetVideoElementsMaster`, `SetVideoElementsDescriptions`, `GenerateVideoElementsConcept`) is a separate Concept workflow that produces a still reference sheet. It is **not** an input to native `GenerateVideo` at this baseline.

## 5. Generate video, import, and place in Sequencer

### Generate video (paid)

1. Confirm explicit credit-spend approval (`ConfirmPaid=true`) before submitting. State that cost is unknown if the live tool definition provides no estimate.
2. Call `GenerateVideo` with:
   - `CapturePath`: exact StudioTwin Capture object path (rate, dimensions, frame count, and control index come from its original snapshot);
   - `SequenceAssetId`: bare UUID matching the verified, saved link on this capture;
   - `FrameAssetId`: bare asset UUID of the restyled Frame image;
   - `Prompt`: video generation prompt;
   - `Profile`: `Model25` or `Depth23`, matching the capture's recorded profile;
   - `ConfirmPaid=true`;
   - `ConfirmReplaceUnimportedResult=false` by default — set `true` only with explicit permission to replace an existing unimported result.
3. Poll the returned job ID with `PollStudioTwinMcpJob` until terminal.
4. On success, preserve **`videoResultId`** (the same ID as the generation job ID) separately from `remoteJobId`. `GenerateVideo` does not import or place the video.

### Import the retained result (non-paid)

1. Call `ImportVideoResult` with the exact `CapturePath` and `VideoResultId` from `GenerateVideo` (not the import's polling job ID and not `remoteJobId`).
2. Poll the separate job ID returned by `ImportVideoResult` with `PollStudioTwinMcpJob` until terminal. Verify `downloadedFile`, `mediaSourcePath`, `mediaPlayerPath`, and `mediaTexturePath`.
3. **Retry import without regenerating.** If download or import fails, retry `ImportVideoResult` with the same `CapturePath` and `VideoResultId`. Do **not** call `GenerateVideo` again; retrying import does not resubmit paid generation or duplicate imported assets.
4. **Editor-process lifetime.** `videoResultId` is retained only in memory for the current Editor process. Restarting Unreal Editor or replacing the retained output invalidates `videoResultId`, so import before restarting.

### Place in the originating Sequencer shot (explicit mutation)

1. Confirm the result is imported, the **original map is already open** (the tool does not switch maps), and the user explicitly approved Sequencer placement (`ConfirmPlacement=true`).
2. Call `PlaceImportedVideo(CapturePath, VideoResultId, ConfirmPlacement=true)`.
3. Verify `placedTrackPath` and `placedSectionPath` in the originating Level Sequence.
4. **Unsaved sequence and Undo.** Placement is Undoable and will not duplicate an already-attached track/section, and it **does not save the Level Sequence**. Report the unsaved state clearly so the user (or an explicitly authorized save step) can save it. Legacy captures without an original map/sequence/timing snapshot remain manual-placement only.

## 6. Report

Include the items `SKILL.md` requires, plus:

- `sequencePath`, capture `Profile`/`Resolution`/`Fps`, and `captureAssetPath`;
- linked `sequenceAssetId` and capture save/link verification status;
- Frame Concept ID, uploaded control PNG asset ID, and generated `frameAssetId`;
- `GenerateVideo` job ID / `videoResultId`, `remoteJobId`, and `ImportVideoResult` job ID;
- imported media paths (`mediaSourcePath`, `mediaPlayerPath`, `mediaTexturePath`, `downloadedFile`);
- `placedTrackPath` and `placedSectionPath` (if placed), plus explicit disclosure that the Level Sequence remains unsaved unless separately saved;
- any warnings, partial results, or skipped stages.
