# Plan

Make the hosted backend release repeatable by checking the command-preparation migration before replacing the live server.

## Scope
- In: The operator preflight, Supabase setup and upgrade instructions, and verification evidence for the documented PostgreSQL query.
- Out: Provider activation, hosted migration or deployment, runtime changes, and native or connected feature changes.

## Action items
- [x] Confirm the first patched backend revision, the migration it requires, and the limitations of the fresh-install checks.
- [ ] Document the catalog-only readiness query and the migration, deploy, smoke and rollback order in `docs/Backend-Operations.md`.
- [ ] Correct the fresh-install migration order in `docs/Supabase-Free-Setup.md` and link its hosted upgrade section to the runbook.
- [ ] Run the documented query on disposable PostgreSQL before and after the migration, with an existing paired space, and with an incorrect RPC signature and permissions.
- [ ] Record results and hosted verification boundaries in `docs/Verification.md` and run repository checks.
- [ ] Publish and review the dedicated branch with `CI Verify`.

## Open questions
- None.
