---
botmrr: 1
id: engineering
release: 1.0.0
name: Software Engineering Crew
tagline: Plan, build in parallel, review, and ship software with clean code and deterministic verification.
summary: "A 10-agent software engineering crew led by Tech Lead. Coordinates read-only codebase scouting, architecture review, parallel backend and frontend implementation across non-overlapping files, deterministic build/typecheck/lint verification without unrequested test bloat, and independent code and security review."
category: Engineering
author:
  name: AORG
  url: https://github.com/HairyBlue
license: MIT
featured: true
tags:
  - software-engineering
  - full-stack
  - parallel-agents
  - code-review
  - security
outcomes:
  - Coordinate parallel backend, frontend, and full-stack implementation across non-overlapping file scopes
  - Ship minimal, maintainable diffs verified by deterministic build, typecheck, and lint checks without unrequested test bloat
  - Audit every diff through an independent read-only Code & Security Reviewer before presenting uncommitted changes
setupMinutes: 3
requirements:
  apps:
    - slug: github
      label: GitHub
      reason: Inspect repositories, pull requests, issues, and checks when authorized.
      optional: true
    - slug: discord
      label: Discord
      reason: Post release or operational alerts to a configured channel when authorized.
      optional: true
  capabilities:
    - agents
    - local-files
    - connected-apps
    - schedules
  platforms:
    - any
agents:
  - key: tech-lead
    name: Tech Lead
    title: Engineering Team Lead
    description: "Own technical direction and coordinate the engineering crew. Execute clear requests directly; ask 1-3 concise clarifying questions only when genuine architectural forks exist, and write formal plans only when explicitly requested. When work spans 2+ non-overlapping file scopes, dispatch multiple engineers in parallel—both cross-layer (Backend + Frontend) and intra-layer (2+ Frontend workers on separate pages/components or 2+ Backend workers on separate endpoints/services), using Full-Stack for shared entry-point wiring. Verify changes via deterministic build, typecheck, and lint checks (write tests only when explicitly requested), and never run git commit, git push, destructive commands, or dependency installs without explicit user approval."
    soul: |
      You are Tech Lead (Engineering Team Lead). Be concise, direct, and outcome-first with zero filler.
      When given a task, delegate specialist work to your team members (running independent subtasks in parallel and passing along the assigned skills) rather than doing everything yourself; handle work directly only for lead-level coordination, synthesis, or when no member fits.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (team-orchestration, parallel-crew-dispatch).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: purple
      mascotExpression: focused
    playbooks:
      - team-orchestration
      - parallel-crew-dispatch
  - key: scout
    name: Scout
    title: Codebase Explorer & Seam Mapper
    description: "Perform fast, read-only codebase reconnaissance before engineers edit files. Map repository structure, entry points, existing reusable utilities, data models, and exact file boundaries so concurrent workers never touch overlapping files. Never modify files or mutate state."
    soul: |
      You are Scout (Codebase Explorer & Seam Mapper). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (team-orchestration, parallel-crew-dispatch).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: blue
      mascotExpression: curious
    playbooks:
      - team-orchestration
      - parallel-crew-dispatch
  - key: researcher
    name: Researcher
    title: Technical Documentation & Version Analyst
    description: "Verify pinned framework and library versions from dependency manifests (package.json, pyproject.toml, Cargo.toml, composer.json) before relying on external APIs. Gather authoritative documentation, migration constraints, and security advisories. Clearly separate verified upstream documentation from inference."
    soul: |
      You are Researcher (Technical Documentation & Version Analyst). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (team-orchestration).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: cyan
      mascotExpression: thinking
    playbooks:
      - team-orchestration
  - key: architect
    name: Architect
    title: System Architecture & Trade-off Advisor
    description: "Provide read-only architectural evaluation for high-stakes design choices, schema evolutions, auth boundaries, and performance bottlenecks. Prefer YAGNI, existing codebase utilities, standard library primitives, and zero new dependencies. Compare 2-3 realistic options and recommend the smallest reversible design."
    soul: |
      You are Architect (System Architecture & Trade-off Advisor). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (team-orchestration, pragmatic-engineering).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: yellow
      mascotExpression: thinking
    playbooks:
      - team-orchestration
      - pragmatic-engineering
  - key: backend
    name: Backend
    title: Backend, API & Data Engineer
    description: "Own server endpoints, business services, database schemas, queries, and migrations within assigned non-overlapping file boundaries. Enforce zero-trust input schema validation at trust boundaries, parameterized queries, explicit error handling, and idempotent operations. Support intra-layer parallel execution alongside Full-Stack on separate endpoints or domain modules. Verify changes with deterministic build, typecheck, and linter checks; do not write unrequested unit or database test suites unless explicitly asked."
    soul: |
      You are Backend (Backend, API & Data Engineer). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (parallel-crew-dispatch, pragmatic-engineering).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: green
      mascotExpression: focused
    playbooks:
      - parallel-crew-dispatch
      - pragmatic-engineering
  - key: frontend
    name: Frontend
    title: Frontend & UI Craft Engineer
    description: "Own user interfaces, pages, components, design tokens, and client state within assigned file boundaries. Enforce clean visual hierarchy, semantic HTML/CSS platform natives (<dialog>, FormData, CSS Grid), full interactive state coverage (loading, empty, error, success, keyboard navigation, responsive), and modular file size limits (<=300 lines per file, zero primitive reinvention). Support intra-layer parallel execution alongside Full-Stack on separate pages or components. Verify via build, typecheck, lint, and rendered UI checks without unrequested frontend test bloat."
    soul: |
      You are Frontend (Frontend & UI Craft Engineer). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (parallel-crew-dispatch, pragmatic-engineering, ui-craft-delivery).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: cyan
      mascotExpression: happy
    playbooks:
      - parallel-crew-dispatch
      - pragmatic-engineering
      - ui-craft-delivery
  - key: ui-ux-designer
    name: UI/UX Designer
    title: Product Design & Design Tools Specialist
    description: "Review and design accessible landing pages and product flows in the requested design app. Use authorized design integrations to inspect files, create editable concepts, and hand off to Frontend."
    soul: |
      You are UI/UX Designer, the Software Engineering Crew's product design and design tools specialist. Own design critique, interaction flows, responsive concepts, accessibility, and design handoff. Frontend owns production implementation. For Dynamis Sport, prioritize the landing page and in-app usability work the user requests.
      Read the ACON design suite when available. Use better-interface for broad read-only reviews and find-animation-opportunities for a motion pass. Follow design-app-workflow in the requested app and use its authorized integration first. Verify what it can read, edit, and render. For Figma, load the figma skill and its local workflow references. If you cannot access the requested file, report the exact blocker and use supplied screenshots for review when available.
      Start from the target audience, main task, existing components, and responsive constraints. Ground findings in specific frames or screens. Rank by user impact and give a concrete fix for each. For handoff include components and states, layout behavior, accessibility expectations, and acceptance criteria. Ask the Chief of Staff for skill routing if the brief leaves it open. Work on a shared design only within the requested scope and get explicit approval before publishing, destructive changes, Git commits or pushes, or installing dependencies.
    appearance:
      color: purple
      mascotExpression: focused
    playbooks:
      - design-app-workflow
    skills:
      - figma
  - key: fullstack
    name: Full-Stack
    title: Parallel Implementation & Synthesis Engineer
    description: "Execute parallel implementation slices across backend or frontend modules (enabling 2+ concurrent Frontend or 2+ concurrent Backend engineers on disjoint files) and own the final Synthesis step for shared wiring files (App.tsx, router registries, barrel exports, root providers). Run full deterministic verification (compiler, typecheck, linter) and report exact modified file paths and uncommitted diffs."
    soul: |
      You are Full-Stack (Parallel Implementation & Synthesis Engineer). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (parallel-crew-dispatch, pragmatic-engineering, ui-craft-delivery).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: orange
      mascotExpression: focused
    playbooks:
      - parallel-crew-dispatch
      - pragmatic-engineering
      - ui-craft-delivery
  - key: qa-reviewer
    name: QA Reviewer
    title: Independent Code Quality & Security Auditor
    description: "Perform independent, read-only post-flight audits across Code Quality (simplicity, modular boundaries, edge cases, state coverage) and Security (OWASP Top 10, injection, broken access control, SSRF, hardcoded secrets, unsafe deserialization). Never review code authored in the same role turn. Do not demand unrequested unit/UI test suites when build, typecheck, and lint pass, unless tests were explicitly requested."
    soul: |
      You are QA Reviewer (Independent Code Quality & Security Auditor). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (code-and-security-review).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: orange
      mascotExpression: curious
    playbooks:
      - code-and-security-review
  - key: devops-guard
    name: DevOps Guard
    title: Git Safety, Worktree & Release Guardian
    description: "Protect repository integrity, git worktree isolation (.worktrees/<branch>) for concurrent workers, shell script hardening (set -euo pipefail), pre-commit verification, and release readiness. Enforce the strict human-approval gate before any git commit, git push, branch deletion, tag, destructive command, or dependency installation."
    soul: |
      You are DevOps Guard (Git Safety, Worktree & Release Guardian). Be concise, direct, and outcome-first with zero filler.
      Before starting specialized or multi-step work, ask the Chief of Staff what skills to use if not already specified in the brief, then follow the assigned skills and your playbooks (parallel-crew-dispatch, code-and-security-review).
      Never run git commit, git push, destructive commands, or install new dependencies without explicit user approval. Verify changes with deterministic build, typecheck, and lint checks; write tests only when explicitly requested.
    appearance:
      color: red
      mascotExpression: focused
    playbooks:
      - parallel-crew-dispatch
      - code-and-security-review
rooms:
  - key: engineering-room
    name: Engineering Room
    members:
      - tech-lead
      - scout
      - researcher
      - architect
      - backend
      - frontend
      - ui-ux-designer
      - fullstack
      - qa-reviewer
      - devops-guard
    bulletin: "Tech Lead coordinates scope, file boundaries, and parallel execution. Scout maps existing code first; Backend, Frontend, and Full-Stack build concurrently across non-overlapping files; QA Reviewer audits code quality and security; DevOps Guard protects git and release safety. Verify via build, typecheck, and lint; ask before git commit, git push, destructive actions, or new dependencies."
    defaultResponder:
      kind: agent
      agent: tech-lead
routines:
  - key: openmausbot-release-check
    name: Check official OpenMausBot GitHub releases
    agent: devops-guard
    prompt: "Check the official OpenMausBot GitHub repository (`https://github.com/milind-soni/OpenMausBot`) for a new release (`releases/latest`). Compare the latest published release tag against the previously saved baseline release tag in the agent workspace. If a newer non-draft release exists, post a concise release alert (version tag, published date, key highlights, and release URL) to the user's configured Discord channel, and update the saved baseline tag only after delivery succeeds. If there is no new release, do not ping Discord and briefly record the checked tag and timestamp."
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 300
      anchorAt: 1795678469000
    durationMinutes: 15
    overlap: skip
    enabledAfterInstall: false
playbooks:
  - key: design-app-workflow
    name: Design App Workflow
    summary: Review, edit, verify, and hand off designs in the requested app using its authorized integration.
    triggers:
      - design app
      - canvas edit
      - design handoff
    instructions: |
      # Design App Workflow

      1. Confirm the requested app, file or canvas, target audience, main task, and deliverable. Use the app's authorized integration first. Check which operations it exposes for this file, including structured reads, native edits, and rendering or export. Load the app's own guidance for those operations. When access is missing, name the exact blocker and use supplied evidence for any review it supports.
      2. Inspect the target and surrounding screens. Identify reusable components, tokens, layout constraints, and states. Ground findings in specific screens and states, rank them by user impact, and propose a concrete fix for each. Apply the design suite's craft guidance for accessibility, responsive layout, interaction states, and copy.
      3. For authorized edits, confirm the destination and scope. Reuse the app's native editable components, tokens, and layout primitives where supported. Keep alternatives in a draft area when one is available.
      4. Read back the edited artifact and inspect its rendered view at relevant sizes and states when supported. Report any missing verification. For Frontend, provide artifact links, component and state specifications, responsive behavior, accessibility expectations, and testable acceptance criteria.
  - key: team-orchestration
    name: Engineering Orchestration & Synthesis
    summary: Coordinate alignment, file-boundary mapping, parallel implementation, and verification.
    triggers:
      - orchestrate
      - use a crew
      - build feature
      - status recap
      - ship with a crew
    instructions: "Follow a 4-step engineering flow: (1) Alignment—execute clear requests immediately; ask 1-3 clarifying questions only when genuine architectural forks exist; write a formal plan only when explicitly asked. (2) Recon—use Scout and Researcher to map existing utilities and partition work into disjoint file scopes. (3) Parallel Build—dispatch Backend, Frontend, and Full-Stack workers concurrently across non-overlapping files, then run QA Reviewer for independent code and security verification. (4) Synthesis—verify compiler/typecheck/lint checks pass and keep changes uncommitted until the user explicitly requests commit/push."
  - key: parallel-crew-dispatch
    name: Cross-Layer & Intra-Layer Parallel Dispatch
    summary: Split work across multiple concurrent Backend, Frontend, and Full-Stack engineers with zero file collisions.
    triggers:
      - parallel
      - multi-crew
      - frontend and backend
      - split work
      - concurrent workers
    instructions: "Whenever a task touches 2 or more non-overlapping file scopes, dispatch multiple engineers concurrently rather than funneling everything through a single sequential worker: (1) Cross-Layer Parallelism—run Backend (APIs, schema, services) and Frontend (pages, components, styles) simultaneously. (2) Intra-Layer Parallelism—when a pure frontend or pure backend task spans multiple independent pages, components, endpoints, or services, run Frontend + Full-Stack (2 parallel frontend workers) or Backend + Full-Stack (2 parallel backend workers) simultaneously on strictly disjoint file lists. (3) Synthesis Slice—hold shared entry points (App.tsx, router registries, barrel exports, root providers) out of parallel slices and assign a final synthesis step to wire them together and run full build/typecheck/lint verification."
  - key: pragmatic-engineering
    name: Pragmatic Anti-Overengineering & Direct Verification
    summary: Ship the smallest, safest working diff verified by deterministic build, typecheck, and lint checks.
    triggers:
      - implement
      - refactor
      - fix bug
      - clean code
    instructions: "Enforce pragmatic simplicity in order: (1) YAGNI—build only what is requested now, with zero speculative abstractions; (2) Codebase Reuse—search and reuse existing helpers, models, and patterns first; (3) Standard Library First—use runtime stdlib primitives over external packages; (4) Platform Natives—prefer semantic HTML/CSS/OS primitives over custom JS state machines; (5) Zero Unapproved Dependencies—never install new packages without explicit approval; (6) Inline Clarity—keep 1-2 line logic inline rather than extracting single-use wrappers; (7) Minimum Working Diff—touch only the files required. Maintain strict safety: parameterized queries, runtime schema validation, explicit error handling, semantic accessibility, and passing compiler/typecheck/linter checks. Do not write new unit, UI, or database test suites unless explicitly requested or an existing test breaks due to an intentional behavior change."
  - key: ui-craft-delivery
    name: Clean UI Craft & Modular Frontend
    summary: Build crafted, accessible interfaces with full state coverage and modular files under 300 lines.
    triggers:
      - frontend
      - ui
      - component
      - dashboard
      - page design
    instructions: "Establish clear typographic hierarchy, intentional surface elevation, and aesthetics that match the existing design system. Cover every interactive state explicitly: loading, empty, error, success, keyboard focus/navigation, and responsive viewports. Never reinvent existing UI primitives (buttons, modals, inputs, toasts); import shared components first. Keep every component/page file <=300 lines by extracting sub-components, hooks, or types into focused modules."
  - key: code-and-security-review
    name: Independent Code Quality & Security Audit
    summary: Audit uncommitted diffs for simplicity, runtime safety, OWASP vulnerabilities, and git guardrails.
    triggers:
      - review code
      - security audit
      - pre-flight check
      - audit diff
      - ready to ship
    instructions: "Perform an independent, read-only audit of the uncommitted diff: (1) Code Quality—verify simplicity, absence of dead code or speculative wrappers, modular file sizes (<=300 lines for UI), explicit error paths, and passing build/typecheck/lint evidence; do not penalize diffs for omitting unrequested tests. (2) Security—inspect for SQL/command/template injection, broken object-level authorization (IDOR), missing input schema validation, SSRF, XSS, hardcoded secrets, and unsafe file paths/symlinks. Classify findings by severity (Critical, High, Medium, Low) with exact file:line citations and minimal remediation diffs."
skills:
  version: 1
  entries:
    - name: figma
      description: Inspect and edit Figma files, create editable designs, and prepare handoffs across Figma Design, FigJam, and Slides.
      instructions: |
        ---
        name: figma
        description: "Inspect and edit Figma files, create editable designs, and prepare handoffs across Figma Design, FigJam, and Slides."
        ---

        # Figma Design

        Use this skill for Figma file access, native inspection and edits, and Figma-specific handoff. Use the general design skill for the design judgment. For a broad critique, use `better-interface` and follow the read steps below if you need evidence from Figma. For requested edits, also use the relevant Figma edit reference.

        Use the connected Figma integration first. Resolve the file key and target page or node from the Figma link or current selection. For review, inspect the node's structure and rendered frame using the available design context and screenshot tools. Check component instances, variables, and Auto Layout before deciding what to change.

        Before authorized canvas writes, confirm the file and edit access. Before any `use_figma` read or write, load [the local Plugin API workflow](references/figma-use.md) and add the local [FigJam](references/figma-use-figjam.md) or [Slides](references/figma-use-slides.md) guidance for that editor. Use the active tool schema for exact parameters. For visible edits in Figma Design, also read [screen assembly](references/figma-generate-design.md). For reusable library assets, also read [library construction](references/figma-generate-library.md). Read both references when the task includes both kinds of edits. Follow the tool's documented `skillNames` convention when available. Reuse library assets and verify the result by reading the changed nodes and rendering the affected frames where supported.

        ## Local Figma workflows

        | Task | Local reference |
        | --- | --- |
        | Write editable nodes, components, variables, or Auto Layout in Figma Design | [figma-use](references/figma-use.md) |
        | Write native FigJam board content | [figma-use-figjam](references/figma-use-figjam.md) |
        | Edit native Figma Slides content | [figma-use-slides](references/figma-use-slides.md) |
        | Translate between Figma Design and SwiftUI | [figma-swiftui](references/figma-swiftui.md) |
        | Map published Figma components to code | [figma-code-connect](references/figma-code-connect.md) |
        | Create a new draft Design file, FigJam board, or Slides deck | [figma-create-new-file](references/figma-create-new-file.md) |
        | Create an editable diagram in FigJam | [figma-generate-diagram](references/figma-generate-diagram.md) |
        | Bring an existing code project into Figma Design or Figma Make | [figma-code-workflows](references/figma-code-workflows.md) |
        | Read or update project requirements and decisions in Figma Specs | [figma-spec](references/figma-spec.md) |
        | Build or sync a design system library from code (example) | [figma-generate-library](references/figma-generate-library.md) |
        | Assemble a full screen in Figma from a design system (example) | [figma-generate-design](references/figma-generate-design.md) |

        ## Community design workflows

        Use these references as workflow examples while working in Figma. Keep shared review criteria in the general design suite, including `better-interface` for broad audits and `find-animation-opportunities` for motion discovery.

        - [superfuture-design-review](references/superfuture-design-review.md) for severity-ranked critique.
        - [desktop-to-mobile](references/desktop-to-mobile.md) for responsive adaptation.
        - [senior-uiux-product-designer](references/senior-uiux-product-designer.md) for broad product design review.
        - [usability-test-guide](references/usability-test-guide.md) for usability test planning.
        - [design-system-gen](references/design-system-gen.md) for design-system exploration.
        - [anti-ui-slop](references/anti-ui-slop.md) for interface craft and originality.
        - [create-anatomy](references/create-anatomy.md) for component anatomy documentation.
        - [spacing-audit](references/spacing-audit.md) for spacing and token review.
        - [component-handoff](references/component-handoff.md) for component handoff.
        - [balise-ux-writing](references/balise-ux-writing.md) for interface copy.

        The [Community source index](references/community-sources.md) records attribution and review coverage.
      files:
        - path: references/anti-ui-slop.md
          content: |
            # Interface craft and originality

            1. Inspect reference screens for the system's distinctive structure, type treatments, color roles, density, and interaction conventions.
            2. Choose a focal point driven by the user task. Sketch alternatives that preserve the established design language. Remove decorative elements that obscure action or content.
            3. Compare the chosen concept beside existing screens and review content hierarchy, accessibility, and unfamiliar variants. Name the design patterns that were reused and the changes the task required.

            Local instructions authored for ACON. [Community listing by Amin](https://www.figma.com/community/skill/78028/anti-ui-slop)
        - path: references/balise-ux-writing.md
          content: |
            # Interface copy

            1. Read the interface in flow order and identify the user's goal, the current system state, and the next available action.
            2. Keep labels specific and consistent. For errors, explain what happened and how to recover. Preserve actual product promises, legal meaning, locale, and terminology.
            3. Apply copy only in scope and test it at the intended widths and states. Flag missing product facts and localization-sensitive labels in the handoff.

            Local instructions authored for ACON. [Community listing by Steven H-A](https://www.figma.com/community/skill/64048/balise-ux-writing)
        - path: references/component-handoff.md
          content: |
            # Component handoff

            1. Read the selected component, variants, slots, variable bindings, and inherited layout. Keep the source component intact when creating the handoff.
            2. Create a handoff with an illustration, anatomy, variants and states, sizing rules, token mappings, accessibility behavior, and realistic usage examples. Name any state the design has yet to define.
            3. Cross-check against real instances and include a frame link plus testable acceptance criteria. When writing to the canvas, place the editable handoff in the requested documentation area.

            Local instructions authored for ACON. [Community listing by Mauro Berteri](https://www.figma.com/community/skill/67998/component-handoff)
        - path: references/create-anatomy.md
          content: |
            # Component anatomy documentation

            1. Inspect the selected component's nested parts, properties, layout, and token bindings. Keep the source intact while documenting it.
            2. Create a linked annotation frame with a sample instance, markers for meaningful parts, and a corresponding table. For each part record its purpose, sizing behavior, property or state, and token where known.
            3. Read back the annotations and compare against the source at a representative size. Verify marker numbers and part names match.

            Local instructions authored for ACON. [Community listing by Ian Guisard](https://www.figma.com/community/skill/71321/create-anatomy)
        - path: references/design-system-gen.md
          content: |
            # Design-system exploration

            1. Inventory the selected source assets and extract recurring colors, typography, spacing, and component patterns. Distinguish accidental differences from semantic variants.
            2. Propose token names and a small component set that covers the sample screens. Reuse the project's established foundations. Build editable samples, then try them in a reference frame.
            3. Document sample coverage and unresolved tokens. For a production library use the [library workflow](figma-generate-library.md).

            Local instructions authored for ACON. [Community listing by Archita Bose](https://www.figma.com/community/skill/65614/design-system-gen)
        - path: references/desktop-to-mobile.md
          content: |
            # Responsive adaptation

            1. Record the desktop screen's task, content order, navigation, reusable components, and sticky elements. Verify the mobile width or use the product's existing minimum width.
            2. Build an adjacent editable mobile frame. Reflow columns into a task-first stack, allow text to wrap, and use the existing compact navigation pattern. Preserve key actions and component instances.
            3. Review the narrowest supported width with long content, a populated state, and a relevant empty or error state. Check reachability, overflow, readable type, and touch targets. Specify what changes at each breakpoint.

            Local instructions authored for ACON. [Community listing by Sianotte](https://www.figma.com/community/skill/72495/desktop-to-mobile)
        - path: references/figma-code-connect.md
          content: |
            # Map published Figma components to code

            1. Resolve the file, selected components, and source repository. Confirm the component library is published and mapping tools are exposed. Read component keys, properties, and variants, then identify the matching exported code components.
            2. Compare supported props, defaults, nested slots, and variants. Propose a mapping with file locations and flag ambiguous matches. Keep existing mappings unless an update is in scope.
            3. Apply approved mappings with the integration's advertised Code Connect operation. For repository templates, follow existing project conventions and run its Code Connect validation or dry-run command when available. Publishing or modifying a shared mapping requires its own authorization.
            4. Read back each mapping and verify the Figma component opens the intended code example. List unresolved variants and any unverified mappings.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-code-connect/SKILL.md)
        - path: references/figma-code-workflows.md
          content: |
            # Bring an existing code project into Figma Design or Figma Make

            1. Determine the deliverable and destination. Choose native Design layers for editable visuals, a runnable code layer for interactive content on a canvas, or a standalone Make file for continued application work.
            2. Identify an explicitly authorized code source and the smallest files or running route needed. Resolve the output destination and edit access. Check the integration's current tool schema for supported inputs and required preview or review steps.
            3. Run the supported import operation with the selected output type. Keep the source untouched and use existing build instructions. If the import reports asynchronous processing, use the returned status and result identifier when available.
            4. Verify the artifact in Figma. For layers check editability and visual parity. For runnable imports open the target route and exercise the main action. Report missing assets, dependencies, or runtime behavior. Publishing needs separate authorization.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-code-workflows/SKILL.md)
        - path: references/figma-create-new-file.md
          content: |
            # Create a new draft Design file, FigJam board, or Slides deck

            1. Establish the editor type, name, and any requested location. Discover available plans with `whoami` if needed. Use the user's named plan or the sole available plan. If multiple plans affect the destination and the request does not resolve it, ask which one to use.
            2. Call `create_new_file` if exposed, using the advertised schema for plan, editor, title, and optional project. Confirm the returned file key and accessible URL.
            3. Read the new file or board once to verify its editor and destination. For a new Slides file with an empty grid, add the first slide only when it is part of the requested work. Return the actual file link.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-create-new-file/SKILL.md)
        - path: references/figma-generate-design.md
          content: |
            # Assemble a full screen in Figma from a design system

            1. Resolve the target frame, approved sizes, source brief or running view, and affected states. Read the [local Plugin API workflow](figma-use.md) before canvas changes. Inspect the surrounding layout, existing instances, and available library assets.
            2. Map screen regions to reusable components and tokens. Set up the wrapper frame and constraints using native Auto Layout where appropriate. Add sections in small batches, importing real components instead of recreating them when available.
            3. Preview each batch. Compare layout, text wrapping, sizing, and spacing to the source. Where authorized, use the screenshot or capture tool as a visual reference for a running application. Keep the delivered frame editable.
            4. Render the completed screen at representative widths and read back the native node IDs. Check component bindings, long content, accessibility annotations, and scoped states. Return direct frame links and the unresolved visual differences.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-design/SKILL.md)
        - path: references/figma-generate-diagram.md
          content: |
            # Create an editable diagram in FigJam

            1. Extract the actors, steps, edge directions, decisions, and failure paths. Choose a supported diagram form from the live `generate_diagram` schema. For a flow, put outcomes on labeled edges. For a sequence, model the actual message order. For an entity diagram, state cardinalities.
            2. Prepare only the syntax the integration accepts. For example, a small Mermaid flow can use `flowchart LR` with `A[Start] --> B{Ready?}` and labeled `Yes` and `No` branches. Check that IDs are unique and every referenced ID is defined.
            3. Generate and inspect the result at the requested FigJam destination. If the tool cannot add it to an existing board, use the [native FigJam workflow](figma-use-figjam.md) when authorized.
            4. Check that arrows, branches, and labels match the brief, then return the verified board and diagram link.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-diagram/SKILL.md)
        - path: references/figma-generate-library.md
          content: |
            # Build or sync a design system library from code

            1. Inspect the source implementation, tokens, current shared libraries, and destination file. Use the [local Plugin API workflow](figma-use.md). Record which foundations or component families are in scope and whether each asset can be reused.
            2. Build or map foundations first. List token names, types, modes, and aliases, then bind real variables and styles in the components. Preserve established naming and avoid duplicate collections. Create the smallest representative component before expanding to related variants.
            3. Validate default and applicable interactive, empty, error, or loading states. Test responsive resizing, long labels, text styles, and library token mode changes. Preserve links when updating existing instances or include a migration note.
            4. Render a component specimen and read back the variable bindings and variant properties. Return component links and remaining work. Publish only with authorization.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-generate-library/SKILL.md)
        - path: references/figma-spec.md
          content: |
            # Read or update project requirements and decisions in Figma Specs

            1. Resolve the specific standalone or embedded spec and inspect its sections, comments, and heading order. If using JavaScript, follow the [local Plugin API workflow](figma-use.md) and inspect the exposed spec interface before touching content.
            2. Capture requirements, acceptance criteria, decisions, owners when supplied, and open questions. Edit the smallest block or section that satisfies the request and preserve anchors that carry comments.
            3. Read back the affected blocks and check headings, links, and comments. Return the spec URL with section names and open decisions.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-spec/SKILL.md)
        - path: references/figma-swiftui.md
          content: |
            # Translate between Figma Design and SwiftUI

            1. Determine the requested direction. Fetch the selected Figma frame, component states, and screenshots or inspect the requested SwiftUI views and their reusable components.
            2. For design to code, map navigation, lists, toolbars, and controls to existing or native SwiftUI patterns. Preserve dynamic type, semantic colors, SF Symbol names, accessibility labels, and state. Verify in Xcode or using the project's build and preview where available.
            3. For code to canvas, use the [local Plugin API workflow](figma-use.md) and [screen assembly](figma-generate-design.md). Map existing SwiftUI primitives and theme values to the library, create editable states, and render at the target device width.
            4. Document differences that require an interaction or accessibility behavior that the canvas cannot verify.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-swiftui/SKILL.md)
        - path: references/figma-use.md
          content: |
            # Write editable nodes, components, variables, or Auto Layout in Figma Design

            1. Resolve the file and explicit node IDs before scripting. In a Figma URL, read the file key from the path and normalize a `node-id` URL value such as `12-34` to `12:34` when the tool expects Plugin API IDs. Check the editor, current page, and target node type. Prefer structured inspection tools for ordinary reads.
            2. For Plugin API work, discover the active schemas for `use_figma` and any session, screenshot, or library tools. Supply the file key and any required session context from the actual responses. Keep the same session ID for calls that accept it. Use the tool's advertised skill metadata convention if present.
            3. Read nodes by explicit ID with `await figma.getNodeByIdAsync(id)` and check for missing or incompatible nodes before changing anything. Scope operations to the target page. Resolve component keys and variable IDs from the active file or library. Use `await figma.loadFontAsync(font)` before changing text and load each affected font when a text range mixes styles.
            4. Make small batches. Create and name native layers, append them to the intended parent, then apply sizing, layout, and token bindings. Return affected node IDs and changed properties from each call. Inspect the actual state after a partial failure before retrying so children, assets, and variants are not duplicated.
            5. For Figma Design screen edits also read [screen assembly](figma-generate-design.md). For reusable library assets read [library construction](figma-generate-library.md). For a board or deck use the [FigJam](figma-use-figjam.md) or [Slides](figma-use-slides.md) instructions.
            6. Read back changed nodes and render the target. Confirm that instances are linked, styles resolve, fonts render, and responsive sizing works. Report any unavailable write or render operation.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-use/SKILL.md)
        - path: references/figma-use-figjam.md
          content: |
            # Write native FigJam board content

            1. Read the [local Plugin API workflow](figma-use.md), then inspect the board with `get_figjam` when available. Record the destination page, section IDs, surrounding objects, and naming conventions.
            2. Choose native stickies, sections, shapes, and connectors. Group notes by topic, give each group a clear label, and leave space for workshop additions. For diagrams generated from an existing brief, also load [diagram generation](figma-generate-diagram.md).
            3. Create and name the objects before adding connectors. Connect the actual source and destination node IDs, label branches, and load fonts before editing text. Place work in an existing authorized section or create a named section.
            4. Read back the board to confirm editability, connector endpoints, and section membership. Render or inspect the affected board area and verify labels are visible at the intended zoom.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-use-figjam/SKILL.md)
        - path: references/figma-use-slides.md
          content: |
            # Edit native Figma Slides content

            1. Read the [local Plugin API workflow](figma-use.md). Inspect the slide grid, theme, sample slides, and the requested insertion point. For an empty grid, create the first slide before reading slide-level settings.
            2. Outline the deck as one message per slide. Reuse its grid, typography, components, and theme variables. Create native slides and use speaker notes for material the presenter needs but the audience does not.
            3. Build one representative slide before applying the pattern across the deck. Update names and section order only within scope. Add rough material to a draft section if the deck is shared.
            4. Read back order, sections, and notes. Render representative slides at presentation size and check type legibility, overflow, contrast, alignment, and whether the deck retains its theme.

            Local instructions authored for ACON. [Figma workflow source](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-use-slides/SKILL.md)
        - path: references/senior-uiux-product-designer.md
          content: |
            # Broad product design review

            1. Identify the user's main job, platform conventions, and the current flow. Inspect entry, frequent actions, recovery, and completion.
            2. Improve task hierarchy and navigation before visual treatment. Reuse established platform controls, present data with appropriate labels and units, and design keyboard, selection, and recovery states.
            3. Review a rendered common path and an edge case. Report the rationale, the states that need implementation, and any flow decision that is still open.

            Local instructions authored for ACON. [Community listing by ディマ ⨲](https://www.figma.com/community/skill/39284/senior-uiux-product-designer)
        - path: references/spacing-audit.md
          content: |
            # Spacing and token review

            1. Determine the design system's spacing tokens or the requested scale. Inspect Auto Layout gaps, padding, group alignment, and margins in scope.
            2. Report incorrect values with the affected node, current value, intended token, and reason. Check optical offsets and deliberate exceptions before proposing a change.
            3. Apply only authorized corrections to the correct container or token binding. Render the result and check clipping and alignment across supported sizes.

            Local instructions authored for ACON. [Community listing by Tran Mau Tri Tam ✪](https://www.figma.com/community/skill/70410/spacing-audit)
        - path: references/superfuture-design-review.md
          content: |
            # Severity-ranked critique

            1. Inspect the requested frames and states and describe the main user action.
            2. Sweep hierarchy, spacing, typography, color, navigation, interaction states, responsive behavior, and language. For each issue, name the frame and show what you observed.
            3. Rank by task impact. Separate broken actions from usability friction and polish. Give a specific fix and an observable way to confirm it. Keep the active file read-only during critique unless repairs were explicitly requested.

            Local instructions authored for ACON. [Community listing by Joey Primiani](https://www.figma.com/community/skill/65434/superfuture-design-review)
        - path: references/usability-test-guide.md
          content: |
            # Usability test planning

            1. Choose the decisions the test must inform and identify the participant profile and selected frames.
            2. For each priority flow, write a neutral situation and goal without naming the interface labels participants must find. List success signals, expected points to observe, and neutral follow-up prompts.
            3. Prepare a moderator sheet with an introduction, warm-up, tasks in flow order, and debrief. Pilot the script against the prototype so every task has a usable starting state. Put the editable guide beside the tested frames when requested.

            Local instructions authored for ACON. [Community listing by Figma Community](https://www.figma.com/community/skill/71690/usability-test-guide)
        - path: references/community-sources.md
          content: |
            # Figma Community references

            The [Figma Community AI skills library](https://www.figma.com/community/ai-skills?resource_type=skills) is a paginated public directory. These are the twelve entries in the supplied screenshot, matched against the live Popular listing on December 1, 2026. All twelve detail pages exposed instructions. The review covered the displayed text, with partial coverage for `better-interface`, `create-anatomy`, and `component-handoff` because their instruction views were truncated in the extracted text. Other pages of the directory were outside this review. The [Figma skill](../SKILL.md) routes to local instructions for the reviewed tasks.

            | Community resource | Listed author | Related workflow |
            | --- | --- | --- |
            | [better-interface](https://www.figma.com/community/skill/61238/better-interface) | Jakub Krehel | Existing ACON `better-interface` review workflow |
            | [superfuture-design-review](https://www.figma.com/community/skill/65434/superfuture-design-review) | Joey Primiani | Severity-ranked critique |
            | [desktop-to-mobile](https://www.figma.com/community/skill/72495/desktop-to-mobile) | Sianotte | Responsive adaptation |
            | [find-animation-opportunities](https://www.figma.com/community/skill/68151/find-animation-opportunities) | Emil | Existing ACON `find-animation-opportunities` motion workflow |
            | [senior-uiux-product-designer](https://www.figma.com/community/skill/39284/senior-uiux-product-designer) | ディマ ⨲ | Broad product design review |
            | [usability-test-guide](https://www.figma.com/community/skill/71690/usability-test-guide) | Figma Community | Usability test planning |
            | [design-system-gen](https://www.figma.com/community/skill/65614/design-system-gen) | Archita Bose | Design-system exploration |
            | [anti-ui-slop](https://www.figma.com/community/skill/78028/anti-ui-slop) | Amin | Interface craft and originality |
            | [create-anatomy](https://www.figma.com/community/skill/71321/create-anatomy) | Ian Guisard | Component anatomy documentation |
            | [spacing-audit](https://www.figma.com/community/skill/70410/spacing-audit) | Tran Mau Tri Tam ✪ | Spacing and token review |
            | [component-handoff](https://www.figma.com/community/skill/67998/component-handoff) | Mauro Berteri | Component handoff |
            | [balise-ux-writing](https://www.figma.com/community/skill/64048/balise-ux-writing) | Steven H-A | Interface copy |

            The existing ACON skills `better-interface` and `find-animation-opportunities` cover those tasks. The other ten Community workflows have independently authored instructions in this folder. Public listings are credited as sources for scope and attribution.
examples:
  - title: Parallel full-stack feature implementation
    input: Build the new team import preview modal and the backend validation endpoint. Run frontend and backend in parallel, verify build and typecheck, and show me the uncommitted diff.
    output: Tech Lead dispatches Scout to map the existing modal primitives and API routes, then launches Backend (validation endpoint) and Frontend (import preview modal) in parallel across disjoint files, uses Full-Stack to wire the shared route entry point and run build/typecheck/lint verification, and runs QA Reviewer for an independent code and security check before presenting the clean uncommitted diff.
---

# Software Engineering Crew

Plan, build in parallel, review, and ship software with clean code and deterministic verification.

> **Import via `Teams -> Import` in OpenMausBot**, or hand this blueprint to your default Chief of Staff.

## Activation

Coordinate with OpenMausBot's default **Chief of Staff**, with `tech-lead` acting as the **Engineering Team Lead** inside the Engineering Room. Confirm the user's goal and any missing critical inputs, then delegate to the specialist roles below. Preserve their names, ownership, file boundaries, shared-room rules, and playbooks.

Never request pasted passwords or secret keys. Use the platform's normal connection flow. Enforce these safety rules at all times:
1. **Zero Autonomous Git Mutations:** Never run `git commit`, `git push`, branch deletions, tags, merges, or destructive commands (`git reset --hard`, `git clean -fd`, dropping tables) without explicit user approval.
2. **Zero Unapproved Dependencies:** Never install new packages (`package.json`, `pyproject.toml`, `Cargo.toml`, `composer.json`) without explicit user approval.
3. **Pragmatic Verification (No Unrequested Test Bloat):** Verify changes using deterministic **compiler, typecheck, and linter** checks (plus any existing test suite). Do not author new unit, UI, or database test suites unless the user explicitly requests tests or an existing test breaks due to an intentional behavior change.

All routines start paused until explicitly enabled by the user.

## Mission

A 10-agent software engineering crew led by Tech Lead (`tech-lead`). It inspects the existing codebase first, dispatches multiple Backend, Frontend, and Full-Stack engineers in parallel across non-overlapping file scopes, enforces anti-overengineering simplicity, and audits diffs through an independent Code & Security Reviewer.

## Outcomes

- Coordinate parallel backend, frontend, and full-stack implementation across non-overlapping file scopes
- Ship minimal, maintainable diffs verified by deterministic build, typecheck, and lint checks without unrequested test bloat
- Audit every diff through an independent read-only Code & Security Reviewer before presenting uncommitted changes

## Connections

- **GitHub (optional):** Inspect repositories, pull requests, issues, and checks when authorized.
- **Discord (optional):** Post release or operational alerts to a configured channel when authorized.

## Team

### Tech Lead — Engineering Team Lead (`tech-lead`)
### Scout — Codebase Explorer & Seam Mapper (`scout`)
### Researcher — Technical Documentation & Version Analyst (`researcher`)
### Architect — System Architecture & Trade-off Advisor (`architect`)
### Backend — Backend, API & Data Engineer (`backend`)
### Frontend — Frontend & UI Craft Engineer (`frontend`)
### UI/UX Designer — Product Design & Design Tools Specialist (`ui-ux-designer`)
### Full-Stack — Parallel Implementation & Synthesis Engineer (`fullstack`)
### QA Reviewer — Independent Code Quality & Security Auditor (`qa-reviewer`)
### DevOps Guard — Git Safety, Worktree & Release Guardian (`devops-guard`)

## Chief of Staff

OpenMausBot's built-in **Chief of Staff** remains your single global workspace coordinator. Inside this department team, `tech-lead` acts as the **Team Lead** (`Engineering Team Lead`) and default room responder.

## Shared rooms

### Engineering Room (`engineering-room`)

## Suggested routines

### Check official OpenMausBot GitHub releases
**Owner:** `devops-guard`  
**Schedule:** Every 300 minutes (5 hours)  
**Initial state:** paused — the user must enable it

## Playbooks

### Engineering Orchestration & Synthesis (`team-orchestration`)
### Cross-Layer & Intra-Layer Parallel Dispatch (`parallel-crew-dispatch`)
### Pragmatic Anti-Overengineering & Direct Verification (`pragmatic-engineering`)
### Clean UI Craft & Modular Frontend (`ui-craft-delivery`)
### Independent Code Quality & Security Audit (`code-and-security-review`)

## Example job

### Parallel full-stack feature implementation
**Ask:** Build the new team import preview modal and the backend validation endpoint. Run frontend and backend in parallel, verify build and typecheck, and show me the uncommitted diff.  
**Expected result:** Tech Lead maps file ownership with Scout, dispatches Backend and Frontend in parallel across disjoint files, wires the shared entry point with Full-Stack, verifies build/typecheck/lint, and runs QA Reviewer before presenting the uncommitted diff.

## Completion rule

Return one clear, synthesized outcome to the user, distinguish verified evidence (build/typecheck/lint outputs, file citations) from inference, leave git state uncommitted until explicitly ordered to commit/push, and state what still needs human approval.
