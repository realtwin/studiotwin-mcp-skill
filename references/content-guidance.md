# Prompting and source preparation

Use this guide for creative briefs and input preparation. Always defer accepted fields and formats to the live tool definition.

## Build a useful brief

Preserve the user's intent and add only details that materially control the result:

- subject or action;
- environment, mood, and style;
- composition or spatial intent;
- duration or temporal behavior;
- technical constraints required by the destination;
- elements to preserve;
- elements to avoid.

Do not silently turn optional creative choices into requirements. When a key ambiguity affects cost or requires multiple generations, ask before submitting.

## Environments

Clarify visual setting, time of day, lighting, weather, horizon and ground behavior, spatial scale, and whether the result must support a specific world-building stage. For image-conditioned work, identify what should be preserved versus expanded or transformed.

Verify the resolved or downloaded environment output before using it downstream.
Without an editor, Remote MCP verification stops at the returned asset metadata and
downloaded file. Inspect or place editor artifacts only through the active host
connector and only when that mutation is authorized.

## Materials

Identify surface type, age or wear, scale, finish, and the source image or texture role. Check whether the workflow expects a single source, a texture set, or a textual brief. Verify resolved or downloaded map roles first. After an authorized import, inspect material artifacts only in the active host.

## Meshes

Choose a source image with a clear subject and useful silhouette. State what geometry matters, expected orientation and scale, and whether materials or textures are required. Remote MCP verifies the resolved or downloaded output without an editor. After an authorized import, inspect Blender artifacts through Blender MCP or Unreal assets through Unreal MCP before using them downstream.

## Audio

Describe the sound event or musical style, genre, mood, arrangement, intensity, duration, perspective, and looping behavior when relevant. For music remix, start from an instrumental music track and specify target style and any desired instruments (or leave instruments unset for prompt-only steering); verify both the `mixed` and isolated `accompaniment` outputs before choosing which to import. Verify the resolved or downloaded output first. Audition an imported asset only in the active host and only when authorized.

## Motion

Describe the performer or object, action, timing, direction, contacts, and transitions. Prepare trajectories, animation sources, skeleton information, and retargeting data exactly as required by the live definition. Respect frame-rate and range validation.

For edit or stitch workflows, identify source clips and desired transition boundaries before submission.

## Iteration

Treat a variant or retry as a new generation with possible cost. Explain what failed verification and what will change before requesting authorization for another call. Prefer targeted correction over blind repetition.
