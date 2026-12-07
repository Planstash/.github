<div align="center">

<img src="https://github.com/Planstash/.github/raw/main/profile/images/banner.png" alt="Planstash: every Markdown plan in your repositories, in one local list that your coding agents share">

![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey)
![MCP](https://img.shields.io/badge/MCP-local%20server-3C46C4)
![.NET 11](https://img.shields.io/badge/.NET-11-512BD4)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

**[Get Planstash](#get-started)** · [Repository](https://github.com/Planstash/Planstash) · [User guide](https://github.com/Planstash/Planstash/blob/main/docs/user-guide.md) · [CLI](https://github.com/Planstash/Planstash/blob/main/docs/cli.md) · [MCP](https://github.com/Planstash/Planstash/blob/main/docs/mcp.md)

</div>

## Stop losing track of your plans

Plans written with coding agents end up scattered across repositories, and the next session does not know what is done, what is in progress or where someone stopped. Planstash collects them into one catalog on your computer and gives agents a local [MCP](https://modelcontextprotocol.io) server to read them, claim them and hand them over.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Planstash/.github/raw/main/profile/images/main-dark.png">
  <img src="https://github.com/Planstash/.github/raw/main/profile/images/main-light.png" alt="The Planstash window: status and repository filters, the plan list, and a plan an agent is working on">
</picture>

| 🔒 Local | 👀 Read-only towards your code | 🔁 Agent neutral |
| :--- | :--- | :--- |
| No account and no telemetry. The only request it makes on its own is an optional update check. | Nothing is ever written into a scanned folder. | Work can move between Claude, Codex, Gemini and other MCP clients. |

## One agent stops, the next one continues

```mermaid
sequenceDiagram
    participant C as Claude
    participant P as Planstash
    participant X as Codex
    C->>P: claim_plan
    C->>P: add_plan_note (progress)
    C->>P: release_plan (what is done, what is next)
    X->>P: get_plan
    P-->>X: plan text and the last handoff
    X->>P: claim_plan
```

## Get started

Planstash runs on **macOS 14+ (Apple silicon)** and **Windows (x64)**. Download it from [Releases](https://github.com/Planstash/Planstash/releases), or [build it from source](https://github.com/Planstash/Planstash#build-from-source) if there is no release yet. The builds are not yet signed, so check the [install notes](https://github.com/Planstash/Planstash#install) for the first launch.

1. **Add a folder** that holds your repositories. Planstash finds their Markdown plans.
2. **Connect your agent** in **Settings > Agents**: Claude Code, Claude Desktop, Codex, Gemini CLI or Antigravity.
3. **Ask it**, inside one of those repositories: *"What plans are open here?"*

## What you get

| | |
| :--- | :--- |
| **One list** | Status, repository and group filters, full-text search and checklist progress |
| **Handoffs** | Claims, progress notes and a note for whoever comes next |
| **Relations** | Dependencies, priority and groups, also across repositories |
| **Activity** | Work per repository and agent, including what looks stuck |
| **Triage** | Old or unclassified plans one at a time, plus a quick note shortcut |
| **Backups** | Daily, and before every upgrade or restore |
| **Everywhere** | Desktop app, terminal UI, CLI and MCP server over one catalog, in 18 languages |

## A closer look

| Activity overview | Repositories |
| :---: | :---: |
| <img src="https://github.com/Planstash/.github/raw/main/profile/images/activity.png" alt="Activity overview: started and closed work, stuck plans and work per agent"> | <img src="https://github.com/Planstash/.github/raw/main/profile/images/activity-repositories.png" alt="One card per repository with its status share, working agents and blocked plans"> |
| **Recent actions** | **Triage** |
| <img src="https://github.com/Planstash/.github/raw/main/profile/images/activity-actions.png" alt="What agents and you did, grouped by day"> | <img src="https://github.com/Planstash/.github/raw/main/profile/images/triage.png" alt="Triage shows one plan at a time with why it is asked about"> |

## Contributing

Issues and pull requests are welcome. Read the [contributing guide](https://github.com/Planstash/Planstash/blob/main/CONTRIBUTING.md) first, and report vulnerabilities privately as described in the [security policy](https://github.com/Planstash/Planstash/blob/main/SECURITY.md). Planstash is [MIT licensed](https://github.com/Planstash/Planstash/blob/main/LICENSE).
