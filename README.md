# Frontend Design Pro Skill

Framework-agnostic frontend design reviewer and builder that produces **professional, non-generic, agency-quality UI** — fast. Works across any type of frontend: landing pages, SaaS apps, dashboards, e-commerce, portfolios, admin panels, and mobile screens.

Works with any framework: **React, Vue, Svelte, Flutter, SwiftUI, plain HTML/CSS/JS**.

---

## What It Does

- **Type-aware building** — Identifies the frontend type (landing page, dashboard, e-commerce, portfolio, app UI, component) and applies the right design priority for it.
- **Anti-generic design** — Actively avoids the 3 most common "AI-look" defaults unless the brief specifically calls for one.
- **Consistent design system** — Enforces a real typography scale, spacing scale, and color discipline on every build.
- **Full state coverage** — Designs empty, loading, and error states, not just the happy path.
- **Speed rules** — Makes reasonable assumptions instead of over-asking, and always ships complete, non-truncated code.

---

## Quick Start

### Claude Code
    claude install-skill /path/to/frontend-design-skill

### Claude.ai
Upload the `frontend-design-skill` folder as a skill in Settings → Capabilities.

### Cursor
Add this repo as a context source. Create `.cursor/rules/frontend-design.mdc` referencing `SKILL.md`, or add it under Project Rules with the `references/` directory attached.

### Codex (OpenAI)
Reference `SKILL.md` and `references/*.md` in your `AGENTS.md` or custom instructions.

### Windsurf / Other AI Editors
Add to `.windsurfrules` or `.ai-rules`, pointing to `SKILL.md` and the `references/` files.

---

## File Structure

    frontend-design-skill/
    ├── SKILL.md
    └── references/
        ├── frontend-types.md
        ├── aesthetic-direction.md
        ├── design-rules.md
        ├── speed-rules.md
        └── self-check.md

---

## Example Usage

Ask your AI assistant:
- "Build a landing page for a coffee subscription brand"
- "Design an admin dashboard for a finance app"
- "Create a pricing component for a SaaS product"
- "Redesign this portfolio site to look more premium"

---

## License

Free to use and modify. Use at your own discretion.
