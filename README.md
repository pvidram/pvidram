# Hi, I'm Pau 👋

Full-stack developer. I work with C# and .NET every day, and I like taking a product all the way: domain model, API, UI, tests, CI and a release people can install.

My side projects are tools I use myself at the gaming table. They also let me try different architectures and keep a disciplined way of working.

## Same problem, two architectures

Both projects help a Dungeon Master run D&D 5e combat, and they are built in opposite ways on purpose: what each one needs drives the design.

| | [dm-companion](https://github.com/pvidram/dm-companion) | [dm-companion-live](https://github.com/pvidram/dm-companion-live) |
|---|---|---|
| **What it is** | Offline app for the DM's tablet, with a players' view on the TV | Online live combat: the DM drives it, the players follow on their phones |
| **Users** | One person, on their own device | Many people at once, in real time |
| **Source of truth** | Plain files: an Obsidian vault (Markdown + YAML), synced by Syncthing | The server: commands → domain → per-role snapshots |
| **Persistence** | The file system, with a watcher and sync-conflict handling | PostgreSQL with EF Core |
| **Platforms** | Android (.NET MAUI Blazor Hybrid), Windows and Linux (Photino) | Responsive web: PC, tablet and phone |
| **Front end** | Razor components shared by three hosts, Konva.js, pdf.js | React 19 + TypeScript, Vite, Tailwind, TanStack Query |
| **Hard parts** | Keeping the MAUI shell thin so almost everything is testable without a device; offline glossary of the SRD 5.2.1 | Optimistic concurrency (`expectedVersion`), hidden information filtered on the server, OpenAPI contract pinned by a test |
| **Status** | Done: [v0.1.1 release](https://github.com/pvidram/dm-companion/releases/latest) with installer, portable zip and AppImage | Work in progress, one PR per plan |

## How I work

- **Design before code.** Each feature starts with a spec and a step-by-step plan, kept in the repo next to the code. Key decisions are recorded as ADRs ([dm-companion](https://github.com/pvidram/dm-companion/tree/main/docs/adr), [dm-companion-live](https://github.com/pvidram/dm-companion-live/tree/main/docs/adr)).
- **Tests first, and plenty of them.** xUnit, bUnit and Testcontainers on the .NET side, Vitest and `node --test` on the JS side: more than 3,000 tests across both projects.
- **Small, reviewable changes.** Conventional commits, one pull request per plan, CI on every push.
- **AI-assisted, human-owned.** I use Claude Code with a spec → plan → implement → review workflow. The agent instructions (`CLAUDE.md`, `.claude/rules/`) are public in the repos, and I review every change and decide on design and trade-offs myself.

The full process for each project is in its CONTRIBUTING guide: [dm-companion](https://github.com/pvidram/dm-companion/blob/main/CONTRIBUTING.md) · [dm-companion-live](https://github.com/pvidram/dm-companion-live/blob/main/CONTRIBUTING.md).

## Stack

- **Back end:** C# · .NET 10 · ASP.NET Core · EF Core · SignalR · PostgreSQL · SQL Server
- **Front end:** React · TypeScript · Blazor · Tailwind · Vite
- **Mobile and desktop:** .NET MAUI (Blazor Hybrid) · Photino
- **Quality and delivery:** xUnit · bUnit · Testcontainers · Vitest · GitHub Actions · Docker · Azure
