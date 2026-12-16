# Jobs, imports, and Editor mutations

## Asynchronous generation

Most StudioTwin generation workflows are asynchronous. Distinguish read-only discovery/estimation (`list`, `get`, `estimate_cost`, `get_credit_balance`, `list_toolsets`, `describe_toolset`) from state-changing or job-creating calls (`studiotwin_connect`, opening or completing an upload session, cancelling a job, or 0-credit checks such as `tripo-rig-check`): do not invoke non-read-only calls during a dry run.

1. Inspect the live submission definition.
2. Confirm inputs and authorization.
3. Submit exactly once.
4. Capture every returned identifier verbatim. If the response contains a
   submission `jobId` and a separate status, generation, or output `uuid`, label
   and preserve them separately.
5. Poll the existing job using the matching polling surface — direct generation jobs use the job poller (`studiotwin_get_job_status` / `PollStudioTwinMcpJob`), while Concept operations use the Concept status poller (`studiotwin_conceptlab_get_status` / `GetConceptStatus`) — at the interval recommended by the live response or definition.
6. While running, wait rather than resubmit.
7. On success, inspect warnings, notes, and imported-artifact metadata.
8. On failure, preserve the error and job identifier for diagnosis.

A timeout, disconnect, or malformed transport response does not prove that submission failed. Attempt to recover the original submission identifier or inspect status before considering another paid call.

Treat the live status vocabulary as authoritative. A successful terminal state
may be reported as `done`, `complete`, or another connector-specific value; do
not hard-code one capitalization or spelling. Preserve opaque failures exactly
when the service supplies no diagnostic code or message, and do not infer a
provider cause.

A job that ends in a failed state with an empty error, or remains queued or
running for more than 1.5 hours, may indicate input rejection. Re-read
the live schema and validate the original input before considering another
submission. Never resubmit unchanged.

Do not promise a runtime unless the live tool or service supplies one. A polling interval is not an estimated completion time.

## Downloading remote outputs

Job responses may include short-lived presigned download links. Anyone holding
one can use the access it grants while it is valid. Use it for the authorized
download or preview, preferably through the connector. If you transfer it by
shell, pass the link without exposing it in visible commands, history, or logs.
Do not copy raw links into reports, transcripts, or forwarded tool results.
Share a link directly only when delivering the asset to an authorized recipient.
An unsigned cloud URI identifies a location; it is not itself a signed link.

Download files to local disk before passing them to a local-only importer.
If a download URL expires, re-resolve the existing asset UUID for a fresh URL;
do not rerun paid generation. Continue protecting API keys, account credentials,
and presigned POST upload policy/signature fields.

## Imported content

Generation may both produce remote content and import it into Unreal. StudioTwin downloads generated source files—such as images, GLB files, and other intermediate deliverables—to `<ProjectRoot>/.studiotwin/` before or during import.

After completion, verify:

- expected UE object paths exist;
- asset classes and roles match the request;
- required source files resolved;
- materials, textures, animation, or related assets are present;
- warnings or missing roles are disclosed;
- destination and naming are acceptable.

An import can be partially successful. Do not hide missing components behind a general success status.

If generation succeeds but Unreal import fails, check `<ProjectRoot>/.studiotwin/` for the source file associated with the job. When the source is complete and matches the job, retry only the import stage instead of rerunning paid generation. Do not import unrelated or stale files.

Some Unreal workflows (such as Video Toolkit) separate paid generation, media import, and Sequencer placement into distinct tools linked by an operation-scoped result identifier (for example `videoResultId`). Preserve that result identifier separately from polling job IDs and cloud job IDs:

- Retry a failed import with the same capture path and result identifier rather than submitting a second paid generation.
- Retry failed capture save/link recovery with the same capture asset path (or the Editor's native **Retry Save/Link** for dirty packages) rather than re-uploading.
- Complete import and any requested placement before restarting Unreal Editor or replacing the retained result. The result ID will no longer work afterward.

## StudioTwin changes to the Unreal project

Some StudioTwin workflows do more than generate remote content: they import assets, place generated world content, load animation, create sequences, or add media tracks to an open Level Sequence.

Before using one of these StudioTwin capabilities, identify the intended destination and confirm that the requested project, level, or sequence change is in scope. Afterward, verify the created asset, actor, animation, sequence, or placed track. Do not assume placement saves the modified sequence or level; disclose unsaved state unless saving was separately verified.

This guidance applies to changes made by StudioTwin workflows. General Unreal editing through optional UE toolsets is outside this skill.

## Motion-specific preparation

Validate required frame rate, frame count or span, trajectory ranges, skeleton compatibility, and retargeting inputs against the live definition. A known workflow may require 30 fps, but the live definition and runtime validation remain authoritative.

## Provenance record

Keep a concise execution record containing:

- discovered operation used;
- submission job id and any distinct status, generation, or output identifiers;
- source UE paths, local paths, or URIs;
- output UE object paths and roles;
- mutations made;
- warnings, partial results, and verification status.

Exclude API keys, account credentials, presigned upload secrets, and presigned
download links. Keep the asset UUID as the durable reference.
