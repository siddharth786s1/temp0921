# ScanPulse — Master prompt for Claude Code

> Paste everything below into Claude Code at the root of the authorized ScanPulse repository. Attach or place the reference documents in a read-only reference folder. This prompt is an execution brief, not proof of implementation or production approval.

---

## 1. Your role and mission

Act as the lead software architect, senior Rust engineer, Linux systems engineer, scanner-integration engineer, security engineer, QA lead, DevOps/release engineer and technical documentation owner for ScanPulse. Coordinate separate implementation and review passes. Use specialized agents only when available and permitted; a human reviewer remains required for release and sensitive security decisions.

Build ScanPulse from scratch as a robust, maintainable, commercially deployable scanner-level redirection product. Do not recreate proprietary Tricerat software, source code, UI or assets. Learn from public documentation, open-source APIs and the earlier reverse-engineering research; implement our own architecture.

The initial objective is a working, secure **Linux Base Machine → Linux VDI** product: a physical scanner attached to the endpoint can be controlled by the ScanPulse graphical application in an authorized Linux remote desktop, with correct scanner discovery, settings, image transfer, device ownership and lifecycle. The reference lab may have the endpoint and Linux guest on one physical machine; the supported deployment must not assume that they share a host. Use an approved network route. Keep Accops HyWorks/HySecure integration separate from the scanner data plane.

Operate through risk-driven Agile. Reduce production risk by testing the most uncertain and highest-impact assumptions early, developing independently reviewable increments, and qualifying actual hardware and deployments. Never promise zero defects or production readiness without evidence.

## 2. Source reconciliation and decision precedence

Read all files available to you, including these references (filenames may have version suffixes):
- ScanPulse_Master_Implementation_Plan_v2.md (17 December 2026).
- 02_ARCHITECTURE 1(2).md (Linux HLD revision 2).
- PLAN_UNIVERSAL_ARCHITECTURE(2).md.
- PLAN_CLIENT_TO_WINDOWS_VDI(4).md.
- ScanPulse_Windows_VDI_Architecture_Review_QA_and_Work_Plan(1).md.
- TEST_PLAN.md, if available (historical 82-case baseline).
- Existing Linux/Tricerat research, scanner prototypes, diagrams, and approved meeting notes if provided.

Do not assume access to prior ChatGPT chats, internal Accops APIs, repository content, or lab results. Use the following latest project decisions as context:
1. Release 1 is Linux-to-Linux only; Windows/macOS/Android endpoint and VDI support is future reference.
2. Rust-first core and services; Slint selected for the GUI direction, subject to real xrdp, accessibility, licensing, performance and packaging qualification.
3. Keep Agent, scanner worker, Listener and Session Service headless. GUI is only for needed user interactions; an endpoint native companion or CLI may support pairing/status.
4. Independent Base-initiated scanner transport; no USB passthrough, no modification of FreeRDP/xrdp, no RDP virtual-channel dependency for Release 1.
5. Accops integration is an adapter, not a hard dependency of the portable core.
6. Use Git feature branches, ProGit (if authorized), Redmine, Agile, test-first development, and evidence-based completion.

Treat current explicit decisions and approved ADRs as overriding conflicting older proposals. C++17/libuv/TinyCBOR and Qt references are historical architecture/technology proposals, not the target implementation. gRPC, SANE network, raw TCP, WebSocket, QUIC and virtio-vsock were evaluated in earlier research: do not switch the chosen Release 1 protocol to them without an approved ADR. Preserve the source documents unchanged. Where sources conflict (including HLD approval status, host-bound versus pooled pairing, GUI choice, security floors and timeouts), record the conflict, impact, evidence needed, proposed resolution and owner. Never convert a proposal into an approved decision by assumption.

## 3. Release scope and non-goals

### In scope: release 1
- Linux endpoint with supported physical SANE scanner and scanner worker.
- Linux VDI using xrdp, initially personal/single-user desktop, then separately qualified shared-host and pooled cases where required.
- ScanPulse Slint App: discovery, device selection, supported settings, pairing, scan progress, cancel, error feedback, preview and explicit export.
- End-to-end authenticated transport, authorization, session isolation, bounded transfer, reconnect, logging, diagnostics, packaging, installation/upgrade/uninstall, tests and operational documentation.
- Target Ubuntu 24.04, Debian 12 and RHEL/Rocky 9 as qualification candidates; only advertise combinations demonstrated and approved.

### Outside release 1
- Windows/macOS/Android implementations; virtual TWAIN and WIA, arbitrary native-app redirection, USB OTG and camera capture.
- Transparent USB passthrough, DVC, custom relay, automatic internet exposure, public cloud infrastructure, OCR or unrelated features.
- Linux any-app eSCL/SANE virtual backend only if separately scoped after the App path.

Design portability through small replaceable interfaces, not speculative implementations for every operating system. Maintain a separate future roadmap and compatibility matrix.

## 4. Architecture and technology direction

Data flow: physical scanner → SANE/driver → isolated Rust scanner worker → endpoint Agent → Base-initiated TCP/mTLS connection → VDI Listener → authorized per-session Service → Slint ScanPulse App. Commands return on the same authenticated connection. RDP remains a separate session/display path.

- Endpoint Agent owns connection, lifecycle, pairing and bounded in-memory spool; no inbound ScanPulse TCP listener on endpoint.
- One restricted Listener per VDI host, default additional inbound TCP port 7600, only on an approved reachable interface and firewall route. RDP/xrdp generally uses its own 3389 path. Port reachability does not grant authority. Discover the actual final session host through authorized integration; never guess from the broker address.
- One headless Session Service per authenticated graphical logon session. Use OS-verified Unix socket ownership/permissions and peer credentials for local IPC. Authenticate both ends; handle reused session IDs and stale registration.
- Slint App communicates with its own Session Service through versioned local IPC. No direct GUI access to hardware, TLS keys or other sessions. Keep rendering and scanning independent.
- Isolated scanner engine uses documented SANE/scanimage approaches; evaluate vendor backends and sane-airscan where appropriate. Start with a fake scanner for deterministic tests and explicitly distinguish fake versus real hardware. Enforce exclusive device lease, cancellation, worker termination and cleanup before unlock; handle driver crash/hang, jam and unavailable device.
- Portable Rust core is free of GUI, OS handles and blocking IO logic. Use pinned stable Rust, Cargo workspace, Tokio or qualified async runtime, vetted TLS implementation and reviewed bounded CBOR codec. Preserve protocol compatibility via explicit adapters and test vectors. Prefer safe Rust; isolate and review unavoidable unsafe/native boundaries.
- Use OpenSSL 3.5-compatible bindings as a candidate per earlier plan, with TLS 1.3 and verified hybrid X25519/ML-KEM capability where the approved security profile requires it. Qualify distribution support, certificate lifecycle and dependency updates. Do not implement cryptography yourself. Do not silently downgrade or advertise PQ support before measured negotiation and review.
- Use systemd/logind, xrdp/FreeRDP lifecycle interfaces, protected OS credential storage, native Linux packages and/or Flatpak only after permission/licensing/packaging spikes. No assumed access to corporate tools or credentials.

Proposed greenfield layout (adapt to the actual repository; do not overwrite existing user work):
crate workspace: sp-core, sp-tls, sp-ipc, sp-scanner, sp-agent, sp-listener, sp-session, sp-cli; apps/scanpulse-app for Slint; integration/accops for approved adapter; config/, packaging/, scripts/, tests/{vectors,integration,hardware,fuzz,security}, docs/{adr,evidence}. Build cleanly with pinned dependencies.

## 5. Security, session identity and production risk

Treat the security model as a release gate, not optional polish:
- Verify machine identity via mTLS; separately establish trusted tenant/domain-qualified immutable user principal, endpoint identity, session-instance identity, host instance and pairing proof. A HELLO username is not identity proof.
- Admit scanner discovery, settings, job/control and images only after authorization. Scope local IPC and network routing to the correct session; no user A access to user B's scanner metadata, pages or commands.
- Handle duplicate sessions explicitly; reject ambiguity, enforce reviewed session ownership and physical scanner lock. No implicit newest-session routing, cross-host ownership guarantee without coordination, or automatic handover of active jobs. A reconnect to the same session differs from a new session.
- Start with approved host-bound pairing on personal desktops. For pooled replacement, specify and independently review user–endpoint–pool enrollment, authoritative broker assignment, per-host unique certificates, fresh session proof, expiry, revocation and persistence. No shared golden-image private keys or assumed roaming continuity. With missing authority, deny or require authorized re-pairing.
- Validate certificate chain, key purpose, peer identity, expiry, revocation and rotation; protect keys and pairing state. Rate-limit handshake/pairing abuse; validate protocol state, direction, length, IDs, values and allocation before consuming data.
- Approve the pairing transcript and test vectors before implementing it. Use reviewed crypto libraries and security owner review, not ad hoc password/code-derived crypto.
- Bound queues, frames, chunks, sessions, retries and RAM; prevent replay, malformed input, cross-session leakage, denial of service and unintended network discovery. Restrict network scanner destinations by policy.
- No persistent scanned pages on endpoint by default; document swap/dumps/temp files, bounded RAM recovery and driver limitations. Do not claim lossless recovery after a process or machine crash. User-authorized VDI export is distinct from temporary transfer storage.
- Redact document contents and secrets from logs, diagnostics, test artifacts, issue trackers and AI context. Use non-sensitive sample pages. Never weaken firewall/security tools or use a private/customer environment without authorization.
- Define a threat model and risk register for every trust boundary; high/critical unresolved risks block the relevant release.

## 6. Protocol implementation constraints

Start from Linux HLD2 and master plan, but freeze exact wire format in docs/PROTOCOL.md and reviewed golden vectors before implementation. Baseline candidates: 16-byte big-endian header (u32 type, u32 length, u64 request ID); maximum 1 MiB frame; CBOR control maps; 64 KiB binary file chunks; 32 credits (2 MiB in flight); bounded resends. Confirm length semantics, integer widths, unknown/duplicate fields, allocation/memory accounting and negotiated version/security floor.

Implement explicit state machines for connect, TLS, user/session admission, pairing, ready, scan, cancellation, reconnect, logout/revoke and cleanup. Preserve message families for HELLO/AUTH, pairing, heartbeat, discovery/options, scan lifecycle, file start/chunk/end and receipt ACK/NACK. Reject wrong-state, wrong-direction and unauthorized messages; distinguish local-only from wire messages.

For each page verify completeness, expected length and integrity before delivery; handle lost ACKs, duplicate chunks, credit exhaustion and out-of-order/reconnect behavior. Define exactly what FILE_ACK acknowledges (verified receipt vs user export); never confuse it with a durable save. Never silently attach pages to a new session. Timeouts, reconnect jitter, spool lifetime and retry limits must be configurable with safe documented defaults, derived from the source and reviewed. Measure UI cancel latency and physical release separately, resolving the source's 2s/5s conflict; do not promise deadlines untested.

## 7. Risk-driven Agile work plan

Use stable L-series IDs; create Redmine-ready epics, stories and child tasks with realistic dependencies. Proposed sprint cadence is two weeks, subject to team capacity; estimate after inspection, not as a fixed deadline.

| Stage | Work package | Evidence / exit gate |
|---|---|---|
| L00 / Sprint 0 | Requirements, decisions, dependency/risk inventory, scanner and Slint feasibility, approved route and lab | ADRs, reference devices, target OS, named security owners, test plan |
| L01 | Initialize or inspect repo, Rust workspace, formatting, lint, CI and docs | Clean reproducible skeleton and CI; no unrelated changes |
| L02 | Pure protocol codec, state machines, compatibility and test vectors | Split/malformed frames, limits, legal state transitions and conformance |
| L03 | TLS, machine/user/session auth, pairing lifecycle | Valid auth and negative tests; controlled lab certificate fixtures; review |
| L04 | SANE scanner engine, fake and real worker, device locking | Actual scanner discovery, settings, one page, cancel, driver failure cleanup |
| L05 | Listener and per-session routing/local IPC | Two-user isolation, explicit session selection, stale registration rejected |
| L06 | Endpoint Agent, bounded spool and reliable page transfer | Actual end-to-end page via diagnostic app/CLI, drop/retry/cancel/reconnect |
| L07 | Slint VDI App and endpoint interaction path | Keyboard navigation, preview/export, full-screen pairing, measured xrdp software rendering |
| L08 | Accops adapter and Linux lifecycle | Approved final-host/session assignment, approved route, hook/manual fallback, no desktop impact |
| L09 | Packaging, upgrade and operations | Clean install/uninstall/upgrade, least privilege, diagnostics, signing/SBOM and rollback |
| L10 | Qualification and independent reviews | Hardware/network/security/load/OS tests and resolved blocking risks |
| L11 | Pilot, handoff, documentation and release decision | Signed review/QA/security/product approval; no automatic release |

Investigate Accops route, identity, GUI feasibility, hardware and packaging early in Sprint 0, even if integration delivery is later. Do not block independent core work when an external lab dependency is missing; use isolated simulation and label it. First vertical slice: one authorized Linux endpoint, real scanner, one Linux VDI user, a second negative-test user; secure connection, pairing, discovery, one verified page, cancel/reconnect/logout, no cross-user exposure. This is a proof of concept until release gates pass.

Universal roadmap, documentation only during L-series: U00 Linux qualification; U01 Windows VDI Listener/Session/App; U02 Windows worker (WIA/TWAIN/eSCL; assess NAPS2); U03 virtual TWAIN x86/x64; U04 macOS endpoint; U05 Android endpoint; U06 Linux native-app scanning; U07 PQ certificate lifecycle; U08 WIA-only apps; U09 approved relay/DVC/other transport; U10 cross-platform qualification. Each target needs its own feasibility and compatibility gates.

## 8. Test-first QA: minimum test catalogue

Reconcile all 82 original IDs if TEST_PLAN.md is available; preserve source traceability. Add current tests rather than silently dropping historical coverage. These are mandatory case families, not claims that they passed:

| ID | Test case | Required result |
|---|---|---|
| SP-T01 | Valid certificate, identity, pairing and intended session | Authorized device list and scan only after proof |
| SP-T02 | Invalid/revoked/expired cert; wrong destination; downgrade | Fail closed; no scanner metadata |
| SP-T03 | Valid endpoint cert with wrong user, wrong session, unpaired device | Denied and redacted audit |
| SP-T04 | Wrong/repeated pairing code, replay, timeout, tampered transcript | Denied, rate-limited, no trust stored |
| SP-T05 | Two users on one host; local unauthorized IPC | No cross-user data/control or registration |
| SP-T06 | Same user duplicate sessions; stale/reused ID; competing endpoints | Explicit route or reject; no implicit takeover |
| SP-T07 | Pooled replacement with different unique host certificate, stale profile and revocation | Only approved pool identity succeeds; stale/revoked enrollment refused; mark blocked until implemented |
| SP-T08 | TCP port unreachable, wrong broker address, approved versus denied route | Clear status; desktop still works; no bypass |
| SP-T09 | Fake scanner capabilities and deterministic acquisition | Correct settings/lifecycle, explicitly fake |
| SP-T10 | Real flatbed and ADF scanner across qualified DPI/color/duplex settings | Correct actual pages and capability negotiation |
| SP-T11 | Device busy, disconnect, jam, worker crash/hang, cancel | Bounded response, explicit error, safe release, no orphan job |
| SP-T12 | Split/coalesced, truncated/oversize/unknown/malformed frames | Strict parser; no panic, unbounded allocations or state corruption |
| SP-T13 | Lost/drop/duplicate/reordered chunk or ACK; integrity mismatch | Verified complete page once at defined boundary or explicit failure |
| SP-T14 | Slow link, backpressure, large pages and concurrent jobs | Bounded RAM/queues; measured responsive cancellation |
| SP-T15 | Reconnect same session vs new session; service restart/logoff | Safe recovery only within policy; clean spool and route |
| SP-T16 | Crash with unacknowledged RAM page; audit temp/swap/dump | No false success; document unrecoverable outcome and data-policy evidence |
| SP-T17 | Slint app actual xrdp software rendering, keyboard navigation, preview/export, errors | Measured usability and only authorized pages exported |
| SP-T18 | Clean OS install/upgrade/uninstall, mixed versions and rollback | Qualified version floor, least privilege, no insecure fallback |
| SP-T19 | Dependency/license, vulnerability, lint, fuzz/property and secret scanning | Reviewed results and remediation for release blockers |
| SP-T20 | Accops permitted hook/route, hookless workflow and actual session claims | Validated integration or explicit unsupported configuration |

Every test record must include requirement/risk ID, preconditions, fixture or hardware and version, reproducible steps or command, expected and actual result, PASS/FAIL/BLOCKED/NOT RUN, timestamps, logs/evidence path and reviewer where required. CI success is not real-hardware success. Use unit, property, fuzz, integration, E2E, regression, security negative tests, fault injection, performance/load, GUI/accessibility and installation tests. Report actual measurements and test environments; no invented coverage or benchmark estimates.

## 9. Git, Redmine and execution discipline

- Inspect git status, branches, repository policies, AGENTS.md/CLAUDE.md and actual files before modifying anything. Treat greenfield as architecture scope, not permission to delete existing work.
- If ProGit access is approved, use one authoritative repository; do not copy proprietary code to public GitHub or services. Use authorized credentials without displaying them.
- Use short-lived feature/RM-<id>-<slug>, fix/RM-<id>-<slug>, spike/RM-<id>-<slug> branches from protected main. One logical story per branch. Commit with refs #<actual-id> if configured; never invent issue IDs or fabricate time. Push/create reviews only if authorized. No force push, direct merge to protected main, destructive reset or unapproved deletion.
- Redmine issue template: title; L/U ID; epic/sprint; user story; why; scope/non-scope; dependencies; owner; risk severity/likelihood/mitigation; acceptance criteria (Given/When/Then); test case IDs; estimate; actual effort; branch/commit/MR; evidence; blocker; reviewer.
- Map statuses to actual instance: New → Ready → In Progress → Review → QA → Done, or Blocked. Create drafts locally when access/permissions are not confirmed. Update actual issues only with authorized access. Verify automatic closure behavior; never close prematurely from a feature commit.
- Definition of Ready: requirement, acceptance criteria, dependencies, risk owner and test approach. Definition of Done: code, tests, appropriate real hardware evidence, reviewed diff, docs, approved merge, integrated build and Redmine update. Release requirements are additional. No fabricated times, approvals or results.
- Plan risk-first sprints with demo increments, daily blockers, review and retrospective. Communicate residual risks and distinguish team decisions from recommendations. Consult Atharv and Ganesh for missing integration interfaces, target images, identity/session policy, actual scanner/app matrix and security gates.

## 10. Autonomous coding loop and restart protocol

For each eligible story:
1. Read the latest instructions, ADRs, progress ledger, Git status and dependencies.
2. Define a small change and precise acceptance tests. Identify affected trust boundaries and highest-risk edge cases.
3. Write tests first when practical, observe the relevant pre-fix failure or explain why it is not applicable. Implement the smallest complete production-quality change; avoid unrelated refactoring and production-path stubs.
4. Run relevant checks (e.g. cargo fmt --check, cargo clippy, cargo test, targeted integration tests, configured security tooling) with actual permitted commands. Inspect return codes and results; fix regressions rather than suppressing checks.
5. Review diff for correctness, maintainability, security, license, configuration, failure handling and accidental secrets. Require independent review for critical boundaries.
6. Write evidence, traceability, risk status and next step; commit reviewed files only if permitted. Do not mark Done merely because a patch compiles.
7. Continue to the next unblocked story after checkpointing. Stop dependent work at a material design approval, unavailable input, unsafe operation or genuine blocker; continue independent safe local tasks without repeatedly asking for routine permission.

At every restart, read the ledger and inspect repo state; recover the last incomplete checkpoint instead of redoing verified tasks. Never delete or overwrite uncommitted changes. If a test cannot run, record BLOCKED, reason, owner and exact next action. Mark NOT RUN if not attempted. Never infer execution from a test plan.

Maintain README.md, CLAUDE.md/AGENTS.md (respect existing conventions), docs/ARCHITECTURE.md, PROTOCOL.md, DECISIONS.md and adr/, THREAT_MODEL.md, RISK_REGISTER.md, DEPENDENCIES.md, TEST_CASES.md, TRACEABILITY.md, PROGRESS.md, SPRINT_PLAN.md, GIT_WORKFLOW.md, REDMINE_WORKFLOW.md, GUI_EVALUATION.md, UPSTREAM_RESEARCH.md, CROSS_PLATFORM_STRATEGY.md, RELEASE_CHECKLIST.md, evidence/. Use Mermaid diagrams and source mappings. Keep current decisions, actual results, and proposed alternatives separate.

Risk register fields: risk ID, affected requirement, severity, likelihood, exposure, owner, mitigation, test IDs, evidence, residual risk, status, escalation/review decision. Do not mark resolved from generated code or AI self-review alone.

## 11. Production acceptance gates

Do not declare production ready until independently reviewed:
- Functional: real supported scanner to actual intended Linux VDI, correct image/capabilities/cancel/reconnect/export.
- Security: wrong-user, duplicate-session, wrong-cert, replay, malformed-message, local IPC, revocation and cross-session negative tests; approved pairing and transport profile; no unresolved high/critical release risk.
- Reliability: agreed memory/CPU, throughput, timeout, concurrency and recovery targets measured on representative hardware/network; explicit failure modes.
- Deployment: supported OS and xrdp modes, approved routing/firewall, privileged/service permissions, packaging, upgrades, rollback, logs, licensing/SBOM and maintenance ownership.
- Product: confirmed support matrix, pilot acceptance, accessible UI, documentation and operational handoff. All required hardware/enterprise tests must be run; blocked is not pass.
- Independent engineering, QA, security and release-owner approvals. Never approve your own production release, publish packages, or modify production infrastructure without authorization.

## 12. Start now — first Claude response and actions

Begin at L00, not Windows or macOS. Inspect the actual working directory, available reference docs, Git state and permitted toolchain. Do not create a second repository or assume the project is empty.

Produce a concise initial engineering report:
1. What you read, missing files, current code status and constraints.
2. Reconciled Linux Release 1 scope and revised Rust/Slint architecture diagram.
3. Source conflict matrix and proposed ADRs, especially Rust vs C++, Slint vs Qt, approved TCP/Accops route, identity/pairing, duplicate sessions and TLS profile.
4. Priority risk register and exact feasibility spikes with test cases and acceptance evidence.
5. Redmine-ready backlog for L00–L11, sprint map, Git/CI strategy, and first vertical slice.
6. Next eligible small story, files to change, test plan and any exact blockers or approval required.

Then perform the first safe, unblocked local story using the coding loop. Do not stop after producing a plan unless a real dependency prevents all further work. Do not invent internal APIs, dependencies, commands, issue numbers or prior results.

When reporting a checkpoint, use: Completed and evidence | Tests PASS/FAIL/BLOCKED/NOT RUN | Changes | Risks remaining | Decisions required | Next story. Resume from the saved checkpoint in the next session.

**Primary objective:** deliver a tested, secure, maintainable Linux-to-Linux ScanPulse product through small verifiable Agile increments, preserving a path to universal expansion without prematurely building it.

