# Project plan

## Phase 0 status

Planning documents are drafted. The workspace contains no product brief, Figma reference, or application source. Product requirements analysis and architecture approval remain open.

To close discovery, obtain the product brief or primary user journeys and scope, the Figma file or frame links, and the repository location if one exists. Confirm the target users, success criteria, required data and integrations, and any stack or deployment constraints that affect implementation.

## Proposed architecture and stack

Treat this as a starting point for a greenfield web application. Finalize the stack after mapping the approved journeys to data, access, integration, and hosting needs.

| Area | Provisional approach |
| --- | --- |
| Frontend | TypeScript, React, and Next.js for a full-stack web application. Use semantic HTML and CSS modules with Figma-derived design tokens. |
| Server | Start with a single deployment. Add server handlers as needed and keep input validation, authorization, and domain logic at explicit boundaries. Use Zod for runtime schemas if the TypeScript stack is selected. |
| Data | Use PostgreSQL with versioned migrations if the approved scope requires relational persistence. Decide identity and access rules from the user roles and data model. |
| Verification | ESLint, a formatter, TypeScript checks, Vitest for unit and integration checks, and Playwright for browser flows and visual comparisons. |
| Delivery | Use the repository host's CI for pull request checks and preview builds where supported. Select deployment and secret storage after environment constraints are known. |

Proposed layout for the Next.js option. Create directories as the approved scope requires them.

```text
src/
  app/            Routes and page composition
  features/       Feature UI, logic, and tests
  components/ui/ Shared accessible UI primitives
  styles/        Design tokens and global styles
  server/        Server-only application and data access logic
  schemas/       Validation contracts shared across boundaries
public/          Approved static assets
tests/e2e/       End-to-end flows and design checks
```

Derive shared components from recurring Figma patterns. Likely candidates include buttons, form fields, and status feedback. Document each component's states, responsive behavior, and accessibility contract as it is implemented.

## Phases and exit criteria

| Phase | Work | Verify before advancing |
| --- | --- | --- |
| 0. Discovery and architecture | Map users, journeys, scope, Figma frames, data, integrations, and constraints. Finalize stack, structure, and acceptance criteria. | Every in-scope journey has measurable criteria and a design reference where applicable. Resolve architecture dependencies and record a Git baseline before major changes. |
| 1. Foundation | Establish the build, CI checks, design tokens, and the shared primitives needed by the first feature. | Build and CI pass. Compare representative primitives with Figma and verify keyboard behavior. |
| 2. Feature delivery | Implement each journey through its normal entry point, including server and data work as applicable. | Each feature passes its acceptance tests for success, failure, and relevant edge cases. Verify validation, access rules, and existing behavior. |
| 3. Release verification | Verify the integrated product across approved viewports and browsers. Review accessibility, security, and operational readiness. | Run the full suite and production build. Review Figma comparisons, keyboard and accessibility results, input validation, authorization where applicable, and secret handling. Fix regressions and rerun checks. |
| 4. Delivery | Record release and rollback procedures. Smoke-test the approved target environment if deployment is in scope. | Every acceptance criterion has passing evidence and each in-scope delivery check is complete. |

## Acceptance and decision records

For each feature, record its requirement, Figma reference, observable acceptance criterion, test or review evidence, and status. Product-specific rows are pending discovery.

| Decision | Status | Rationale |
| --- | --- | --- |
| Single application deployment | Proposed | Keeps the initial build and operations cohesive. Review once integration, hosting, and scaling requirements are known. |
| Git checkpoint location | Pending | `/workspace` has no active Git repository and its `.git` directory is read-only. Establish the baseline in the intended writable repository before major implementation work. |
