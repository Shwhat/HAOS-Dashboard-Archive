# HAOS Dashboard Archive

**Development status: planning — no installable app or release yet.**

A proposed Home Assistant OS app (add-on) to reduce dashboard clutter by safely archiving dashboards and restoring them when needed.

Home Assistant can hide dashboards from the sidebar. Dashboard Archive is intended to go further: save a verified copy of a dashboard's configuration and metadata, then remove its active registration. Restore it on demand without recreating it manually.

## Planned capabilities

| Capability | Planned behavior |
| --- | --- |
| Archive and restore | Remove a supported dashboard from active use after verified capture; restore its layout and settings. |
| Hide and show | Control sidebar visibility without unregistering a dashboard. |
| Backup | Save copies without modifying live dashboards. |
| Dashboard management | Search, categories, tags, bulk actions, import/export and duplication. |
| Revision history | Compare revisions, schedule backups and roll back explicitly. |
| Dependency checks | Warn about missing entities, resources and navigation links. |

The first release targets user-created, UI-managed storage-mode dashboards. Built-in, default and YAML-managed dashboards will be protected from destructive archiving. Archiving does not remove devices, entities, helpers, automations, scripts or custom-card resources.

## Proposed architecture

A single Home Assistant Ingress sidebar interface, Python/FastAPI backend, React/TypeScript frontend, Core WebSocket adapter, and persistent local archive files with SQLite indexing. Target platforms: HAOS on amd64 and aarch64, subject to validation.

```mermaid
flowchart LR
  A[Active dashboard] --> B[Capture configuration and metadata]
  B --> C[Durable verified archive]
  C --> D[Remove live registration]
  C --> E[Restore and verify]
  E --> A
```

The proposed implementation avoids editing Home Assistant internal .storage files. API contracts, administrator access and crash recovery must be validated before enabling destructive actions.

## Roadmap

- Feasibility: verify API contracts, Ingress, admin authorization and recovery in isolated HAOS.
- v0.1.0: safe archive, restore, hide, backup, persistent storage and UI.
- v0.2.0: organization, import/export, bulk management and dependency checks.
- v0.3.0: version history, comparison and scheduled backups.
- v1.0.0 candidates: YAML and view-level archiving, templates, migration and optional Git integration.

These are planned milestones, not released features. Detailed development requirements and agent starting prompts are maintained separately in the owner's central development library; authorized contributors may access them there. No central agent instructions are copied into this repository.

## Installation

Not available yet. Installation and upgrade instructions will be published after app packaging and HAOS testing are complete.

## License

See [LICENSE](LICENSE).
