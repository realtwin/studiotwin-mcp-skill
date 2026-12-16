# Connector: Unreal Engine MCP

**Status: live.** This is the primary, supported StudioTwin MCP surface today.

## What it is

For Unreal Engine, StudioTwin does not ship a standalone MCP server. This
connector is the **StudioTwin Unreal Engine plugin** exposed through Epic's
**Unreal MCP plugin**
(`ModelContextProtocol`, shown as "Unreal MCP" in the Plugin Browser). The Unreal
MCP server runs inside the Unreal Editor process and advertises the StudioTwin
toolkits to an MCP client (Claude Code, Cursor, VS Code, Gemini, Codex, …) over a
**local** HTTP connection (documented default `http://127.0.0.1:8000/mcp`).

Consequences that shape every session:

- **Discovery uses Epic's three meta-tools.** Unreal MCP advertises
  `list_toolsets`, `describe_toolset(toolset_name)`, and
  `call_tool(toolset_name, tool_name, arguments)` rather than flat top-level
  StudioTwin tools. Pass the bare method name as `tool_name` (without the
  toolset prefix shown in `describe_toolset`), use the live **lower-camelCase**
  JSON argument keys (enum values keep their exact live casing), and parse each
  tool's serialized string `returnValue`. Some reflected fields (such as
  `customName` or `sourceAssetId`) appear in `required` even when `""` is valid
  for automatic/empty behavior — follow the live schema.
- **Live tool definitions are the authority.** The docs below describe the
  human-facing plugin UI; the MCP tool names, schemas, defaults, and async
  behavior come from runtime discovery, not from this file. Never guess a tool
  name or schema, and never copy a historical credit figure into a paid call.
  Live UE MCP schemas do not currently publish credit estimates — disclose that
  cost is unknown unless separately verified before requesting spend approval.
  (See the operating policy in `SKILL.md`.)
- **It is local and unauthenticated at the transport.** Do not expose the server
  for remote access. Cloud auth to StudioTwin is via the plugin's `st_` API key,
  configured in Project Settings — never in chat or MCP arguments.
- **Generation is cloud-backed and metered in credits.** Tools submit to the
  StudioTwin cloud service; most are asynchronous (submit once → poll the job id).
- **Many tools also mutate the open Unreal project** (import assets, place world
  content, load animation, create sequences). Most non-video generation tools
  bundle paid generation and Editor import in a single call without a
  `confirmPaid` flag, so confirm both spend and project mutation scope before
  calling them. Downloaded intermediates land in `<ProjectRoot>/.studiotwin/`.

## Capability groups (toolkits)

Stable orientation only — discover the live tools at runtime. Each maps to a
StudioTwin toolkit visible under **Tools → STUDIOTWIN** in the Editor:

| Toolkit     | What it does (image/text → asset)                          | Docs |
| ----------- | ---------------------------------------------------------- | ---- |
| Motion      | human animation from text/trajectory; edit, stitch, retarget, load | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/motion-toolkit/ |
| Environment | HDR environment maps from text/image; upscale, outpaint; env-map → world | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/environment-toolkit/ |
| Mesh        | 3D mesh from an image reference; auto-rigging, retopology, and local rigged GLB import | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/mesh-toolkit/ |
| Material    | PBR material from texture/image/text references           | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/material-toolkit/ |
| Audio       | sound effects and music from a text brief                 | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/audio-toolkit/ |
| Video       | capture a Sequencer shot, generate video from a restyled Frame, import, and place in Sequencer | https://docs.studiotwin.ai/docs/ue-plugin/toolkits/video-toolkit/ |

Builds with MCP support may also expose **ConceptLab** tools (including Frame and Video Elements Concepts) and shared upload/polling tools (`UploadAsset`, `PollStudioTwinMcpJob`). Discover the live toolsets before acting — do not assume every `3.0.0+` build exposes every toolkit.

For the native Sequencer capture-to-video workflow (when the installed build exposes Video Toolkit), follow [../ue-video.md](../ue-video.md). Native Unreal Engine MCP is separate from [StudioTwin Remote MCP](remote-mcp.md); Remote MCP cannot capture from or place media in an open Sequencer.

Detailed capability-selection and prompting guidance: [../capabilities.md](../capabilities.md),
[../content-guidance.md](../content-guidance.md). Job / import / mutation handling:
[../operations.md](../operations.md).

## Requirements

- Unreal Engine **5.8 or newer** for the native Unreal MCP path. StudioTwin plugin
  builds also support Unreal Engine 5.6 and 5.7 for Editor workflows, but those
  versions do not provide the native Unreal MCP path described here. Each build
  is compiled against one specific engine version and must match the project.
- **StudioTwin UE plugin `3.0.0` or newer.** The MCP surface exists only in
  `3.0.0+`. Earlier builds (e.g. `2.6.1`) install and expose the Editor toolkits
  but advertise **no MCP tools**, so discovery finds nothing regardless of engine
  version. If the installed build is below `3.0.0`, treat MCP as unavailable and
  ask the user to update from Fab (see [Unreal onboarding](../onboarding/unreal.md)) before retrying.
  Newer toolkits such as Video Toolkit require a matching StudioTwin plugin build
  that exposes them; confirm availability through live tool discovery first.
- StudioTwin UE plugin installed + enabled, with a valid `st_` API key.
- Unreal MCP plugin (`ModelContextProtocol`) enabled; optional **All Toolsets**
  plugin to also expose Unreal's default toolsets. The Toolset Registry is a
  dependency of Unreal MCP and is enabled automatically.

Full account and connector setup: [registration and API key](../onboarding/register.md),
then [Unreal onboarding](../onboarding/unreal.md). For an incomplete or uncertain
setup, start at the [setup router](../setup.md).

## Authorities

- Epic Unreal MCP: https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-mcp-in-unreal-editor
- StudioTwin plugin install: https://docs.studiotwin.ai/docs/ue-plugin/installation/
- StudioTwin toolkits index: https://docs.studiotwin.ai/docs/ue-plugin/toolkits/

> Credit costs per tool are published at
> https://docs.studiotwin.ai/docs/dashboard/guides/how-credits-work but change
> over time and are per-model. Use them for user-facing onboarding estimates
> only; for a paid MCP call, the **live tool definition** is authoritative.
