# StudioTwin MCP setup

Use this page only to choose and follow the correct setup path. Keep setup user-led: the agent explains the steps, attempts connection and discovery, and reports what remains unresolved. Never ask the user to paste an API key into chat.

## Ordered setup checklist

Choose one connector and complete every linked page in order:

### Remote MCP / no DCC

1. [Register and create the StudioTwin API key](onboarding/register.md).
2. [Connect hosted StudioTwin Remote MCP](onboarding/remote-mcp.md).
3. After connection succeeds, use the [Remote MCP runtime guide](connectors/remote-mcp.md).

Setup is complete when the active client discovers the live StudioTwin tools without a paid generation.

### Blender

- **Local capture and packaging:** [Install and verify the Blender components](onboarding/blender.md), then check for capture support in the [Blender Video Toolkit workflow](blender-video.md). No StudioTwin account, API key, or Remote MCP connection is needed.
- **StudioTwin cloud workflow:** [Register and create an API key](onboarding/register.md), [connect Remote MCP](onboarding/remote-mcp.md), and [verify the Blender components](onboarding/blender.md) for any local operations. Follow the [Blender runtime guide](connectors/blender-mcp.md).

### Unreal Engine

1. [Register and create the StudioTwin API key](onboarding/register.md).
2. [Install and connect the StudioTwin UE plugin and Unreal MCP](onboarding/unreal.md).
3. After connection succeeds, use the [Unreal MCP runtime guide](connectors/ue-mcp.md).

Setup is complete when the active client discovers the live StudioTwin capability groups without a paid generation.

## Shared follow-up

- Credits and cost expectations: [onboarding/credits.md](onboarding/credits.md)
- Connection failures: [troubleshooting.md](troubleshooting.md)

Do not skip ahead to a runtime guide when setup is incomplete. Do not invent endpoints, credentials, tool names, or client configuration syntax.