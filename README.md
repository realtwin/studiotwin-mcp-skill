# studiotwin-mcp-skill

An [AgentSkill](https://modelcontextprotocol.io) for operating **StudioTwin's** cloud asset-generation platform through MCP — animation, environments, meshes, materials, audio, and video for virtual production.

The skill is deliberately **operating guidance, not a tool catalog**: live MCP tool definitions are always the authority for names, schemas, costs, and limits. It never hardcodes or guesses them.

## Connectors

- **[Unreal Engine](references/connectors/ue-mcp.md)** — live, primary. StudioTwin UE plugin via Epic's Unreal MCP plugin, served locally inside the Editor.
- **[Remote MCP](references/connectors/remote-mcp.md)** — live, host-agnostic, editor-free access to the same cloud backend. It can operate standalone and is required for StudioTwin cloud operations from Blender.
- **[Blender](references/connectors/blender-mcp.md)** — released workflow using StudioTwin Remote MCP for cloud activity, official Blender MCP for Editor access, and the StudioTwin Blender addon for supported downloaded files. Blender motion import is in progress.

## Layout

```
SKILL.md                              # entry: routing and operating policy
references/
  setup.md                            # canonical ordered setup router
  onboarding/
    register.md                       # shared registration, workspace, API key, and hygiene
    remote-mcp.md                     # canonical hosted Remote MCP connection setup
    unreal.md                         # StudioTwin UE plugin + Unreal MCP setup
    blender.md                        # official Blender MCP + StudioTwin addon setup
    credits.md                        # shared credits and cost expectations
  connectors/
    ue-mcp.md                         # UE runtime contract
    remote-mcp.md                     # hosted Remote MCP runtime contract
    blender-mcp.md                    # Blender orchestration and import behavior
  destinations/
    threejs.md                        # three.js and WebGPU browser delivery
  video.md                           # Remote MCP video generation with one concept frame
  ue-video.md                        # native Unreal Engine Video Toolkit workflow
  blender-video.md                   # Blender shot capture and image-sequence packaging
  capabilities.md                    # map intent to capability family
  operations.md                      # async jobs, imports, Editor mutations
  content-guidance.md                # prompting and source preparation
  troubleshooting.md                 # failure diagnosis and recovery
```

## Onboarding via the skill

Incomplete setups always start at [references/setup.md](references/setup.md), which routes the user through one ordered path:

- Remote MCP: [registration/API key](references/onboarding/register.md) → Remote MCP connection → Remote MCP runtime
- Blender: [Blender components](references/onboarding/blender.md) → Blender runtime; add registration and Remote MCP for cloud operations.
- Unreal: [registration/API key](references/onboarding/register.md) → Unreal components → Unreal runtime

## Status

The Unreal Engine, Remote MCP, and Blender asset-import setup routes are released. StudioTwin Blender motion import remains in progress. Video generation runs through Remote MCP where the connected environment exposes it, and natively in Unreal Engine 5.8+ when the installed StudioTwin plugin build exposes Video Toolkit. [Blender shot capture and packaging](references/blender-video.md) require a build with Video Toolkit support.

## License

[MIT](./LICENSE) © 2026 RealTwin Solutions Inc.

---

_StudioTwin is a product of RealTwin Solutions Inc._
