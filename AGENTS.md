# AGENTS.md

## Repository state
- This repository currently contains only project documentation and the pitch; there is no application source, package manifest, build config, or test suite yet.
- Do not invent or document npm scripts until package files and executable configuration exist.

## Project requirements
- Treat grade access and storage as security-sensitive: data-security wins over usability when they conflict.
- Preserve the proposed stack unless the project proposal is intentionally changed: TypeScript, Node.js/Express, React, SQLite, and Vitest.
- Design for a responsive desktop/mobile browser UI; do not introduce native-app requirements.
- Keep NotenTracker unofficial: it must not replace official reports or certificates.

## Scope boundaries
- First implementation priority: student overview, teacher CRUD for grades, and visible grade/average calculations.
- Do not implement these proposal non-goals without an explicit requirement: learning materials, timetables, attendance, chat/messaging, or grade-system imports.
- Any extra authorization surface beyond students and their teachers is out of the initial scope.

## Security and domain rules
- Enforce server-side authorization; a student may access only their own grades and a teacher only grades for assigned classes/subjects.
- The project proposal assumes teachers use different grading and weighting systems. Make weighting and grade rules configurable or explicitly modeled rather than hard-coding an Austrian 1–5 average alone.
- Grade-calculation code is high-risk; test boundary values, missing grades, weighting, and target-grade calculations. Vitest is the proposed test framework.
- Backups and personal-data handling must be operational requirements, but no implementation or deployment convention is documented yet.

## Repository guidance
- Read `README.md` and `docs/ProjectProposal.md` before changing product scope or architecture.
- Keep pitch and proposal changes consistent: `docs/Pitch/index.html` presents the pitch and `docs/ProjectProposal.md` records scope, goals, risks, and technology.
- The README links a Figma prototype; use it for intended UI structure, not as executable application behavior.
