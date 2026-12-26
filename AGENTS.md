# Instructions for AI Coding Agents

## Project

CineBook is a movie ticket booking web application. Initial project setup is authorized while product discovery continues.

## Source of truth

Before performing project work, read the relevant documents in the `docs/` directory:

- `docs/PRODUCT-REQUIREMENTS.md` for product behaviour and business rules
- `docs/DESIGN-SYSTEM.md` for visual and interaction decisions
- `docs/ARCHITECTURE.md` for technology and system decisions
- `docs/IMPLEMENTATION-PLAN.md` for approved implementation order
- `docs/PROGRESS.md` for current status and next steps

These documents are the project's single source of truth. If they conflict with a newer explicit instruction from the product owner, stop and reconcile the documentation before implementing the affected work.

## Current restriction

The product owner authorized restoration of the initial Next.js setup only. Keep the dashboard removed. Obtain explicit approval before installing software or starting further implementation.

## Working rules

- Communicate in simple language and explain unavoidable technical terms.
- Treat the product owner's ideas as the foundation, while constructively identifying risks and better alternatives.
- Do not turn brainstorming ideas into requirements without approval.
- Clearly distinguish proposals, recommendations, and finalized decisions.
- Discuss major product and technical decisions before implementing them.
- Work on one major topic at a time during discovery.
- Consider normal journeys, mistakes, interruptions, failures, security risks, and misuse.
- Avoid unnecessary scope and complexity without weakening reliability or security.
- Read relevant documentation before every implementation task.
- Keep all six documents consistent after an approved decision or meaningful implementation change.
- Update `docs/PROGRESS.md` after every meaningful implementation task.
- Do not create additional documentation files without explicit approval.
- Preserve existing user work and avoid unrelated changes.
- Verify completed implementation work in proportion to its risk.

## Commits and pushes

- Keep each commit focused on one decision in one file. Split separate decisions in the same file and changes across multiple files into as many commits as needed.
- Use `feat(<exact file path from the repository root>): <short summary>` for every commit. Include the filename and extension, and use forward slashes for directories.
- Keep the summary short and specific. For example, `feat(docs/ARCHITECTURE.md): define one seating layout per screen`.
- Keep commits local. Never push unless the user explicitly asks you to push. A request to commit alone does not authorize a push.

## Approved documentation set

Maintain only these six documentation files:

- `docs/PRODUCT-REQUIREMENTS.md`
- `docs/DESIGN-SYSTEM.md`
- `docs/ARCHITECTURE.md`
- `AGENTS.md`
- `docs/IMPLEMENTATION-PLAN.md`
- `docs/PROGRESS.md`

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
