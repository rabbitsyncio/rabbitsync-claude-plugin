# RabbitSync for Claude

[RabbitSync](https://rabbitsync.io) keeps records in sync between your apps, with AI-powered syncs. This plugin
connects Claude to your RabbitSync account, and teaches it to create and manage those syncs.

## What's in it

**The RabbitSync MCP server**, at `https://mcp.rabbitsync.io/mcp`. It gives Claude [tools](https://docs.rabbitsync.io/mcp/tools)
to list, create, change, run and delete syncs, and to settle conflicts.

**Three skills:**

| Skill | Ask, for example |
| --- | --- |
| `set-up-sync` | "Set up an AI-powered sync between two of my apps." |
| `fix-failing-sync` | "Which of my syncs are failing, and why?" |
| `resolve-conflicts` | "Go through my sync conflicts with me." |

The plugin runs nothing on your computer: it has no scripts and no hooks.

## Before you start

You need a RabbitSync account, with a trial or a plan. You can create one at
[app.rabbitsync.io](https://app.rabbitsync.io). Connecting your apps to RabbitSync is done there too.

The first time, Claude opens a RabbitSync page where you sign in, choose the account and its permissions, and click
**Approve**. In Claude Code, run `/mcp` and choose **rabbitsync** to sign in.

## What Claude can see and do

- Claude can do only what you approve, and never more than you can do in RabbitSync yourself. See
  [permissions](https://docs.rabbitsync.io/mcp/permissions).
- What you ask of your syncs is sent to the RabbitSync server, and to no other service. RabbitSync reads and writes the
  apps you connected to it.
- Claude can't read what is in your records until you allow **Read record contents**, which it asks for when you want to
  see the values in a conflict. RabbitSync keeps none of those values.
- The skills tell Claude to ask you before it creates, changes or runs a sync, and before it settles a conflict.

To end Claude's access, [disconnect it in RabbitSync](https://docs.rabbitsync.io/mcp/connected-agents#disconnect-an-agent).

## Help

[Documentation](https://docs.rabbitsync.io/mcp) · [Support](https://docs.rabbitsync.io/help/support) ·
[Privacy policy](https://rabbitsync.io/company/privacy-policy) · [Terms](https://rabbitsync.io/company/terms-of-service)

## License

[MIT](LICENSE)
