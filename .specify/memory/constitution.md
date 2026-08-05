<!--
Sync Impact Report
- Version change: 0.0.0 → 1.0.0
- Modified principles: N/A (initial ratification)
- Added sections:
  - Core Principles (I–V)
  - Technology Stack & Constraints
  - Development Workflow & Quality Gates
  - Governance
- Removed sections: N/A
- Follow-up TODOs: None
-->

# Interior Design Website Constitution

## Core Principles

### I. Component-First Architecture

Every feature is built as a self-contained, reusable React component before being composed into pages or layouts. Components MUST be:

- Self-contained with clear, single-purpose responsibility
- Independently testable in isolation
- Documented with props, usage examples, and edge cases
- Composable — no hidden cross-component state coupling

Page-level composition MUST reuse existing components; duplication of UI logic across pages is prohibited. Shared UI primitives (buttons, cards, modals, image galleries) MUST live in a dedicated components directory and be imported wherever needed.

### II. Responsive & Accessible Design (NON-NEGOTIABLE)

The website MUST deliver a consistent, usable experience across desktop, tablet, and mobile breakpoints. Accessibility is a first-class requirement, not an afterthought.

- All pages MUST be responsive from mobile-first breakpoints upward
- Semantic HTML MUST be used (nav, main, section, article, figure, figcaption)
- All interactive elements MUST be keyboard-navigable with visible focus states
- Images MUST include descriptive `alt` text; decorative images MUST use empty `alt=""`
- Color contrast MUST meet WCAG 2.1 AA standards (4.5:1 for normal text)
- Forms MUST have associated labels and validation error messaging

### III. Visual Quality & Performance

As an interior design website, visual presentation is the core product. Performance MUST NOT be sacrificed for aesthetics — both MUST be achieved together.

- High-quality imagery MUST use lazy loading and appropriate formats (WebP where supported)
- Image galleries MUST implement progressive loading or placeholders to avoid layout shift
- Lighthouse performance score MUST remain ≥ 90 on key landing pages
- First Contentful Paint MUST be under 2 seconds on average hardware
- Animations and transitions MUST be smooth (60fps) and respect `prefers-reduced-motion`
- No render-blocking resources on critical path above the fold

### IV. Test-First Development

Tests MUST be written before or alongside implementation. Untested code is considered incomplete.

- Unit tests MUST cover component rendering, prop handling, and state logic
- Integration tests MUST cover key user flows (navigation, gallery interaction, contact forms)
- Visual regression tests MUST guard core UI components against unintended changes
- Test files MUST live adjacent to the component they test (`.test.jsx` / `.test.tsx`)
- CI MUST fail on regressions; coverage MUST not decrease between commits

### V. Simplicity & Maintainability

Start simple and add complexity only when justified. YAGNI (You Aren't Gonna Need It) applies to dependencies, abstractions, and features alike.

- Prefer React built-ins and standard patterns over external libraries
- Every new dependency MUST be justified against existing capabilities
- State management MUST use the simplest viable approach (local state → context → external store, in that order)
- Code MUST be readable and self-documenting; comments explain "why", not "what"
- No premature optimization — profile before optimizing

## Technology Stack & Constraints

### Core Stack

- **Framework**: React JS (functional components with Hooks)
- **Build Tool**: Vite (fast dev server and optimized production builds)
- **Language**: JavaScript (ES2020+); TypeScript optional but encouraged for new modules
- **Styling**: CSS Modules or Tailwind CSS — consistent choice across the project
- **Routing**: React Router for multi-page navigation

### Constraints

- No jQuery or other DOM manipulation libraries — React is the single source of truth for the DOM
- No global CSS pollution — styles MUST be scoped (CSS Modules, Tailwind utilities, or styled-components)
- Third-party dependencies MUST be reviewed for bundle size, maintenance status, and license
- Environment variables MUST be used for any configurable values (API endpoints, analytics keys)
- No secrets or API keys committed to the repository

### Image & Media Handling

- Interior design imagery is central; a consistent asset pipeline MUST be defined
- Source images MUST be optimized before commit (compressed, correctly sized)
- Responsive image sets (`srcset`) MUST be used for hero and gallery images
- A CDN or static asset optimization MUST be configured for production

## Development Workflow & Quality Gates

### Workflow

1. **Spec-Driven**: Every feature begins with a specification (`/speckit.specify`) before implementation
2. **Plan**: Technical implementation plan MUST be created (`/speckit.plan`) and reviewed
3. **Tasks**: Work MUST be broken into actionable tasks (`/speckit.tasks`)
4. **Implement**: Tasks executed in order (`/speckit.implement`)
5. **Review**: Code MUST be reviewed for constitution compliance before merge

### Quality Gates

- **Linting**: ESLint MUST pass with zero errors; warnings MUST be resolved or explicitly justified
- **Formatting**: Prettier MUST be applied; no formatting diffs in commits
- **Tests**: All tests MUST pass; new code MUST include tests
- **Build**: `npm run build` MUST succeed without errors
- **Accessibility**: Manual or automated a11y audit MUST pass on new pages/components
- **Performance**: Lighthouse audit on changed pages; regressions MUST be addressed

### Branching & Commits

- Feature branches MUST be used (`feature/`, `fix/`, `docs/` prefixes)
- Commit messages MUST follow conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`)
- Constitution amendments MUST be committed with `docs: amend constitution to vX.Y.Z`

## Governance

This constitution is the supreme governing document for the Interior Design Website project. It supersedes any conflicting practice, convention, or ad-hoc decision.

### Amendment Procedure

- Any team member MAY propose an amendment with rationale
- Amendments MUST be documented with a Sync Impact Report (prepended as HTML comment)
- Version MUST increment per semantic versioning:
  - **MAJOR**: Principle removal or incompatible redefinition
  - **MINOR**: New principle/section or materially expanded guidance
  - **PATCH**: Clarifications, wording, typo fixes
- `LAST_AMENDED_DATE` MUST update to the amendment date
- All open PRs MUST be reviewed against the amended constitution before merge

### Compliance

- All code reviews MUST verify constitution compliance
- Complexity beyond the principles MUST be justified in the PR description
- Use `.specify/memory/constitution.md` as the runtime reference for development guidance
- Deviations MUST be documented as an explicit, time-bound exception with a remediation plan

**Version**: 1.0.0 | **Ratified**: 2026-08-05 | **Last Amended**: 2026-08-05