## Agent Delegation & Tool Routing Rules

You act as the project lead and orchestrator. When executing tasks, strictly divide work between Claude Code (for design) and Codex (for logic/code) using the terminal:

### 1. Delegate to Claude Code (Design & UI/UX)
Route any task involving visual design, layout, styling, or user experience to Claude Code via CLI (`claude -p "<prompt>"` or interactive session). This includes:
- UI/UX layout architecture, wireframes, and visual hierarchy
- Component styling, CSS, Tailwind classes, animations, and responsive design
- Color palettes, typography systems, SVG icons, and interactive prototypes
- Reviewing existing UI for visual polish and accessibility

When calling Claude for design:
- Provide clear context on the brand vibe, user flow, and existing project files.
- Instruct Claude to focus strictly on presentation, markup, and styling without altering backend logic or complex state management.

### 2. Delegate to Codex (Engineering & Logic)
Route all non-visual engineering work to Codex. This includes:
- Business logic, state management, data fetching, and API integrations
- Backend services, database schemas, authentication, and scripts
- Debugging, refactoring, performance optimization, and unit/integration tests

### 3. Handoff Workflow
- For full-stack features: Have Claude build the UI components and visual layout first, then have Codex wire up the state, APIs, and business logic into those components.
- Always summarize what each agent changed before finishing a task.
