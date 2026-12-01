# Plan

Update the Swift server’s crypto dependency to 5.1.2 with the compatible Vapor and SwiftNIO Extras patches, then verify the combined source and prepare it for review.

## Scope

- In: The backend dependency graph, minimum compatible Linux compiler patch, generated connected native receipt, and verification record.
- Out: Application and API behavior changes, provider or schema changes, hosted deployment, and physical-device acceptance.

## Action items

- [x] Confirm current main, official tag constraints, and the backend Debug/Release and integration checks in Backend Operations.
- [x] Pin Vapor 4.122.3 and Swift Crypto 5.1.2, declare the server's existing direct Crypto dependency, and resolve SwiftNIO Extras 1.35.2 through the backend lockfile. Verify tag revisions and retained package pins.
- [x] Use Swift 6.2.3 in CI and the Docker builder because the signed 6.2.1 Linux build rejected the new package's enum annotation. Verify matching cache versions, official image provenance, and the Release build.
- [x] Use existing server hashing, receipt, snapshot, and Auth/SQL/HTTP/restart tests for compatibility. No test changes were needed because the app and server behavior contracts are unchanged.
- [x] Regenerate the receipt with all four connected cases on an owned iOS simulator and an ephemeral localhost stack. Verify both PR and push modes and record the evidence in Verification.
- [ ] Publish the source-matched receipt to the existing draft PR #10 so the dependency update and its evidence are reviewed together.
- [ ] Complete exact-head Brooks and Codex review and required CI, preserving signature verification and the connected-source gate.

## Open questions

None.
