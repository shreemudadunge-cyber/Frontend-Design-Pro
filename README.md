# Frontend Design Pro

A framework-agnostic AI agent skill and design-system reference pack for building clean, deliberate, non-generic user interfaces across landing pages, SaaS apps, dashboards, e-commerce, portfolios, admin panels, and mobile screens.

Works across **React, Next.js, Vue, Svelte, Flutter, SwiftUI, and plain HTML/CSS/JavaScript**.

---

## Key Capabilities

- **Type-Aware Architecture** — Classifies the UI type first (landing page, dashboard, e-commerce, portfolio, app UI, or component) and prioritizes layout and hierarchy accordingly.
- **Anti-Generic Design Discipline** — Avoids repetitive boilerplate defaults by selecting a deliberate aesthetic direction before writing code.
- **Consistent Design System** — Enforces cohesive typography scales, spacing rhythm, and disciplined color palettes.
- **Complete UI State Coverage** — Accounts for hover, focus, empty, loading, and error states alongside the happy path.
- **Pre-Delivery Self-Check** — Structured verification checklist in `references/self-check.md`.

---

## Repository Structure

```text
Frontend-Design-Pro/
├── README.md
├── SKILL.md
└── references/
    ├── aesthetic-direction.md
    ├── design-rules.md
    ├── frontend-types.md
    ├── self-check.md
    └── speed-rules.md
```

---

## Usage

### Clone the Repository

```bash
git clone https://github.com/shreemudadunge-cyber/Frontend-Design-Pro.git
```

### AI Coding Assistants

- **Claude Code / Agent Skills**: Point your local skills directory to the cloned `Frontend-Design-Pro/` folder containing `SKILL.md`.
- **Cursor**: Add this repository as a context source and reference `SKILL.md` and `references/*.md` in `.cursor/rules/`.
- **Codex / AGENTS.md**: Reference `SKILL.md` and `references/*.md` from your project instructions.
- **Windsurf / Other AI Editors**: Point `.windsurfrules` or `.ai-rules` to `SKILL.md` and the `references/` directory.

---

## License

Free to use and modify at your own discretion.
