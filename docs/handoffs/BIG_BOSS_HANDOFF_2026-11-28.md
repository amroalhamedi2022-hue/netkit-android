# NetKit — Big Boss handoff

Snapshot: 2026-11-28. Documentation only; README/open PR metadata reviewed, not full code audit or fresh CI/device certification.

## Product and constraints
Local-network Android toolkit independent from Remote Control. HTTPS sharing, QR, LAN/SAF, FTP/SFTP, diagnostics; no claim that local-only hotspot gives Internet or guarantees 5 GHz.

## Observed development checkpoint
PR #7 fd21e7c1baa61f1df945749ce85a6d7506459953 stacked on PR #6 45978934df999d4009552b57ef4173a3a2d2c411.

## Authoritative plans and evidence
docs/BUILD_RESUMPTION_2026-10-22.md; README.md; PR #6/#7.

## Execution sequence and acceptance
1. Reconcile stacked ZIP path/quota hardening, session expiry and transfer progress. 2. Test real two-device HTTPS transfer, resume, large-file digest, SAF cleanup and malicious archives. 3. Verify TLS fingerprint/session token, no unsolicited exposure, network loss and permission revocation. 4. Confirm signed update and real throughput.

## Build and test
bash qa/run_jvm_tests.sh; python3 qa/check_static.py; then branch Android CI and real devices. Portable tests do not prove Android acceptance.

## Resume procedure
Read AGENTS.md if present, original plans, current default branch, open PR heads/base/ancestry, exact SHA Actions and artifacts; compare against this snapshot. Choose the newest compatible cumulative implementation, never overwrite newer changes. Record completed / remaining / blocked with exact commit and test evidence. Work in substantial nonduplicate batches; build at meaningful milestones, not each change. Before publishing, check package/version/signing continuity, licenses, offline/privacy policy and real-device acceptance where applicable. Do not infer completion from PR title or CI alone.

## Private handoff boundary
Owner-only material (keys, passwords, private data, ROMs, personal documents, original restricted assets) stays outside GitHub in access-restricted owner storage. Consult the private Big Boss Drive register. No secret values or private links are included here. If missing, record blocker; do not generate replacement keys for installed apps.

## Cross-project law
A lot of work to reach our goal as perfect as possible and as masterpiece as possible at best time. Master functionality in a masterpiece app. Evidence over claims; optimize time/cost; no duplicated work.
