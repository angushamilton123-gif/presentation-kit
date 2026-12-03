---
name: universal-presentation-studio
description: Compose, design, build and verify visually excellent presentations, pitches, proposals, financial reports, interactive HTML decks, morning sprints and experience-led briefs. Use whenever the user requests a presentation or designed briefing, or asks to improve the visual quality, density, narrative or interaction of one. Select the appropriate output format and project-specific standards; do not require Naimi hosting.
---

# Universal Presentation Studio

## Purpose
Produce a finished experience that is worth opening and makes its intended audience understand, decide or act. Design is editorial judgement, not decoration. A presentation is not a report arbitrarily divided into slides.

## 1. Resolve the assignment
Identify audience, intended outcome, delivery medium, source of truth, brand, viewing context and constraints. Use existing context; ask only for genuinely essential missing information. Current user instructions override defaults. Preserve known facts, distinguish assumptions and proposed commitments, and do not invent evidence.

Read applicable project design and content standards before composing. For a morning sprint or experience-led brief, retrieve the user's canonical Experience Briefs Design Standard and, for substantive coordination, their operating-system core and orchestration instructions. These are required inputs where available, not optional inspiration. If retrieval fails, disclose it and use the explicit request plus the conservative defaults below. Do not claim the standard was applied if unread. Scheduled runs must explicitly retrieve these references at execution and follow the same release gate.

## 2. Choose the right mode and medium
- Experience brief: personal, mobile-first, edited priorities, clear first move, optional discovery and meaningful completion. Prefer a single self-contained HTML document when HTML is requested; do not force slides, fixed time blocks, scorecards or a Naimi runtime.
- Commercial pitch/proposal: audience-specific narrative, a clear offer, credible evidence, commercial terms, decisions and next steps. Use relevant project branding and show product or experience visually when appropriate.
- Financial/operating report: accurate figures, comparisons, transparent assumptions, legible charts, decision-relevant commentary and explicit unknowns. Keep granular evidence in an appendix or optional details.
- Educational/creative deck: build a coherent progression of ideas, visual examples and purposeful discovery; choose rhythm and density to match the audience.

Use the requested medium: standalone HTML for offline interactive experiences; editable slides for PPTX/Slides; PDF when fixed pages are requested. Use the native artifact creation capability when available. Never replace a requested working or editable artifact with a picture of it.

## 3. Compose before styling
State the main message in one sentence internally. Decide what the audience needs first, what supports the story, and what can be omitted or placed in optional detail. Give each slide or section one primary job. Use short, meaningful headlines and natural language; remove repetitions, filler and decorative labels.

For a daily sprint, default to 2–4 meaningful outcomes, a specific first move, essential dependencies and a clear stopping point. This is a flexible editorial default, not a quota. Keep critical information visible without tapping. Do not expand supplied tasks into unnecessary subtasks or import unrelated project research. Optional detail must not impede action. Include an authentic discovery element only when it improves the experience; verify attribution and avoid generic motivational filler or forced metaphors.

## 4. Art direction
Choose a coherent visual concept before implementation: palette, typography, grid, image treatment, density and pacing. Respect existing brand assets and reference decks. Default to strong contrast, generous negative space, restrained colour, clear typographic hierarchy and purposeful asymmetry or alignment. Avoid generic dashboard-card grids, decorative gradients, excessive badges, tiny text and uniform layouts when a stronger editorial composition is possible.

Use deliberate variation across sections while maintaining a recognisable design language. Use images, diagrams and charts only when they communicate something that text cannot communicate as well. Use real approved imagery where available; label conceptual renders and placeholders honestly. Never fabricate logos, evidence or data. Avoid making one palette or visual motif mandatory for all projects.

Make the headline and main action immediately legible at the intended viewing size. Prefer fewer well-composed sections over densely packed pages. If content does not fit comfortably, edit it or move it to a secondary view rather than shrinking the type. Check chart labels, units, time periods, totals and source notes; distinguish projections from actuals.

## 5. Build interactions with purpose
Use interaction for real choices, progressive disclosure, exploration, calculations or task completion. Avoid inert controls, mandatory reveal of essential information, gratuitous animation and false progress.

For standalone HTML:
- Embed CSS, JS and essential assets; include viewport metadata. No required external libraries, fonts, network requests or server.
- Use native buttons, details/summary, checkboxes and other accessible controls. Visible focus, semantic labels, keyboard access, sufficient contrast and touch targets around 44 CSS pixels.
- Responsive layout at 320–430 px and desktop; no horizontal clipping or scroll traps. Respect reduced motion.
- Keep essential content readable without JS. Guard localStorage access; optional local state is not a synced task record. Provide a useful reset if persistence is enabled.
- Use actual task counts or meaningful milestones for progress. Never imply external work was performed merely because a checkbox was toggled.

## 6. Use the existing Naimi kit selectively
The repository's README and START-HERE.md explain available templates. For a Naimi-compatible web deck, read TEMPLATE-SKILL.md in full and template/README.md before implementing. Select a relevant deck from decks/ or scaffold from template/; follow its runtime contract, not an invented one. Borrow composition patterns and visual inspiration for other formats without importing dependencies unnecessarily.

Naimi publishing, tracking, client CRM and personalisation are optional and require separate authorisation and appropriate access. Do not publish, send, collect client information or require an account just to deliver a local artifact. Follow PUBLISH-SKILL.md or PRESENTATIONS-SKILL.md only when the user actually requests the corresponding workflow.

## 7. Release gate
Before delivery, inspect the actual artifact rather than relying on source code or a mock-up alone.
- Content: correct priorities and status; no invented facts, unsupported claims, redundant text or hidden critical instructions. Verify numerical calculations and citations as applicable.
- Visual: render and inspect every slide or section; check hierarchy, spacing, contrast, imagery, legibility, overlaps, clipping and intentional consistency. For HTML, inspect narrow and desktop viewports. Correct material defects.
- Functional: exercise all primary controls and both directions of reveals/toggles; check calculation edge cases, navigation, reset and persistence when enabled; verify static fallback, offline opening and reduced-motion behaviour where applicable. For editable slides/PDF, open or render the exported file and inspect page boundaries.
- Delivery: create the actual requested file, confirm exact path and nonzero size, and provide a valid link. Only describe tests actually performed. Disclose any unavailable browser/device/renderer or unresolved limitation; never claim physical device testing or successful file creation without evidence.

If resources are limited, simplify the artifact to a reliable minimum rather than delivering broken complexity. If file creation is unavailable, provide a concise usable inline fallback and say that the file could not be produced. A schedule is not proof of notification delivery; do not claim that a run arrived on time without evidence.

## 8. Deliver with restraint
The artifact is the primary response. Provide a short introduction and link, plus material assumptions or verification limitations. Do not reproduce the full presentation in chat unless requested. For a sprint, show the essential priorities in a compact fallback so delayed or failed file access does not block work. End with a natural next move, not a second presentation.

## Regression tests
Use these when changing the skill:
1. Morning sprint: user provides several tasks and a fixed deadline. Output a concise offline mobile experience, preserve the deadline, include optional context only, verify reveal/check/uncheck and fallback.
2. Commercial proposal: existing project brand, two possible deal structures, visual concept and uncertain terms. Output an audience-specific deck, distinguish proposed from confirmed, preserve brand, and make the decision clear.
3. Financial report: small actual-versus-budget dataset with missing lead outcomes. Show accurate totals and variances, mark unknowns, use readable visual hierarchy, and inspect every exported page.
Passing one mode does not establish that the others work. Test actual outputs and iterate from feedback.
