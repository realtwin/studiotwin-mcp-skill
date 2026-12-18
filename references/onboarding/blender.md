# Onboarding: Blender

**Asset import is released.** Local shot capture and packaging require a build with [Video Toolkit support](../blender-video.md).

Public setup authority: https://docs.studiotwin.ai/docs/blender-addon/mcp-setup

For StudioTwin cloud operations, complete [registration and API-key creation](register.md), then [connect and verify Remote MCP](remote-mcp.md). Skip this for local capture and packaging. Do not duplicate or improvise Remote MCP configuration here.

When the target is an already-open interactive Blender scene, do not launch a
second Blender process—including a headless or background process—for setup or
verification. Verify only through the connected official Blender MCP bridge and
require the intended scene to report `background: false`.

## Ordered setup

1. **Install Blender 5.1 or newer.** Keep the intended `.blend` open for verification.
2. **Install official Blender MCP.** Follow Blender's [MCP Server guide](https://www.blender.org/lab/mcp-server/). Install and enable its add-on, enable **Allow Online Access**, and confirm its preferences report **Server is running**. Keep the bridge on loopback (`localhost`; documented default port `9876`) and never expose it to a network.
3. **Connect the official MCP server.** Use the active MCP client's supported route: the latest `.mcpb` from the official [releases](https://projects.blender.org/lab/blender_mcp/releases), or the official [stdio source setup](https://projects.blender.org/lab/blender_mcp/wiki/Setup) using `uv --directory <clone-path>/mcp run blender-mcp`. When defaults change, keep `BLENDER_MCP_HOST` and `BLENDER_MCP_PORT` consistent with the Blender bridge. If the newly configured tools do not become available through reconnect or hot-load, ask the user to restart or reconnect the current agent harness session and resume the same task or conversation.
4. **Check bridge reachability.** Verify directly—or ask the user to confirm—that the local Blender MCP bridge is reachable from the environment where the agent harness is running, including across WSL, containers, VMs, remote machines, or other network namespaces. `localhost` refers to the harness environment and may not reach Blender across such a boundary. Keep the bridge loopback-only; if it is unreachable, report the boundary rather than exposing the bridge to a network.
5. **Install the StudioTwin Blender addon.** For asset import, download the `.zip` from the [StudioTwin Blender addon releases page](https://github.com/realtwin/studiotwin-blender-addon/releases). For shot capture, use a build with [Video Toolkit support](../blender-video.md). In **Preferences → Get Extensions**, choose **Install from Disk**, select the `.zip`, enable **StudioTwin**, and grant its declared local-file permission. The addon is not an MCP server, makes no network requests, and stores no API key.
6. **Verify official Blender MCP.** Call a read-only summary tool, then use `execute_blender_code` to return `bpy.app.background` and the Blender version. The intended open scene must report `background: false`.
7. **Verify the addon.** Through a read-only code call, discover the enabled addon module named `studiotwin` or ending with `.studiotwin` and import it. For asset import, verify `apply_environment_map`, `import_model`, `import_material`, and `import_audio` are callable. For capture, verify the entry points in the [Video Toolkit workflow](../blender-video.md#verify-the-local-capability).

Official Blender MCP can execute LLM-generated Python without guards. Blender recommends a virtual machine or system without sensitive data. Do not use an untrusted scene, expose the bridge, or interpolate untrusted text into executable code.

Local setup is complete when the official Blender MCP connects to the intended scene and the addon exposes the functions needed for the request. Cloud workflows additionally require Remote MCP. Do not run a paid generation merely to test setup. Installing the StudioTwin Blender addon does not install official Blender MCP.

StudioTwin Blender motion import is **in progress**. Do not attempt or improvise it until the live addon exposes it.

After verification, use the [Blender MCP runtime guide](../connectors/blender-mcp.md).