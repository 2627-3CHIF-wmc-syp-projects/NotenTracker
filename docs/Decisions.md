# Project Decisions

These decisions record the outcomes of the NotenTracker grilling session.

## Product and scope

- **Decision:** Build NotenTracker as a potentially school-approved, real-use web product, not only as a presentation prototype.
- **Primary users:** Students and teachers.
- **Official-status boundary:** The system is not the official school grade record and must not replace reports or certificates.
- **Parents and school management:** Not included in the initial release. Access will require later authorization and approval.

## Roles and operations

- **Grade entry:** Teachers enter and maintain grades directly.
- **Reading grades:** Students access their own grades. This access does not replace the school's official process.
- **Authorization:** Students may access only their own data. Teachers may manage only assigned classes and subjects.
- **Authentication:** Prefer integration with the school's existing identity system; otherwise, use a separate account system only until approved otherwise.
- **Operations:** School IT owns approval, infrastructure, policies, backups, and operational responsibility. The development team owns implementation and technical reliability.

## Product boundaries

The initial scope is:
- Central student grade overview.
- Teacher create, edit, and delete operations for grades.
- Automatic averages and target-grade calculations.
- Desktop and mobile browser support.

The initial scope explicitly excludes learning materials, timetables, attendance, messaging, and automatic import from existing school systems.

## Technical direction

- TypeScript
- React frontend
- Node.js and Express backend
- SQLite storage
- Vitest testing

The stack may be changed only by recording a documented project-level decision.

## Safety and quality

- Data security has priority over usability when the two conflict.
- Authorization must be enforced on the server, not only in the interface.
- Grading and weighting assumptions must be modeled explicitly instead of assuming one universal calculation rule.
- Grade calculations require tests for boundary values, missing grades, weights, and target-grade scenarios.
- Personal data handling and backups require an approved operational process before real deployment.

## Open items to verify through interviews

- Whether the school currently provides an identity system suitable for integration.
- Whether teachers use a common or different weighting system per subject or class.
- Whether teachers expect bulk grade entry or individual entry workflows.
- Whether students need semester, yearly, or subject-level averages.
- Which privacy notices and approval processes the school requires.
- Whether school IT can support SQLite, backups, updates, and responsive web hosting in the target environment.
