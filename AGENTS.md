# Engineering instructions

Use [PROJECT_PLAN.md](PROJECT_PLAN.md) to track scope, technical decisions, acceptance criteria, and phase evidence. Apply technical lead, design, frontend, backend, QA, security, and operations perspectives at each relevant review.

## Workflow

- Complete and verify each phase against its exit criteria before advancing. Resolve failures and record the verification evidence.
- Before major changes, run `git status`, review the diff, and record a checkpoint commit or the existing clean commit SHA. Preserve unrelated workspace changes and keep commits focused.
- Document significant decisions in the project plan. Record the context, options, decision, tradeoffs, and verification or reversal conditions.

## Implementation standards

- Use the approved stack and repository conventions. Prefer strict types, readable names, explicit interfaces at boundaries, and consistent formatting.
- Start shared UI with approved design tokens and accessible primitives. Extract repeated patterns when they have the same behavior. Keep feature-specific components with the feature.
- Match the approved Figma frames, tokens, assets, and interaction states. Record design gaps and resolve any that affect acceptance. Verify responsive behavior between reference widths.
- Use semantic HTML, accessible names, visible focus, keyboard navigation, appropriate contrast, and accessible validation feedback. Use WCAG 2.2 AA as the proposed QA baseline pending project confirmation.
- Validate all user-controlled inputs at trusted boundaries, including parameters, payloads, and uploads where used. Use client-side validation for timely feedback. Enforce authorization server-side where protected actions or data exist.
- Keep secrets in server-side environment variables or the deployment secret store. Keep real values out of source control, client bundles, logs, and examples.
- Use the normal user entry points to verify behavior. Cover happy paths, error states, and relevant edge cases for every feature. Run applicable lint, type, test, and build checks. Add a regression test when existing coverage would miss the defect.
- Record the feature, acceptance criterion, test or review performed, and result. Fix regressions and rerun affected checks before closing the phase.
