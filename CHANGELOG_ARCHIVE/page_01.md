# CHANGELOG ARCHIVE — page 1 of 2

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.9.16] - 2026-04-08

### Changed (August 15, 2026 — Wave 157k: rootPulse Step Handler Activation)

- **rootPulse graph step handlers**: New `rootpulse.ledger_commit` and `rootpulse.query_commit` JSON-RPC methods — loamSpine's permanence step in the `rootpulse_commit` graph. Accepts graph-step-compatible inputs (`cas_ref` hex hash, `signed_provenance` object) from upstream steps (rhizoCrypt dehydration → bearDog signing). Auto-creates dedicated `rootpulse-provenance` spine. Returns composite `ledger_ref` (`spine_id:hash:index`) for downstream sweetGrass attribution braids.
- **New `rootpulse` domain**: 2 methods registered in niche (METHODS, DOMAINS, SEMANTIC_MAPPINGS, OPERATION_COSTS). MCP tool definitions (`rootpulse_ledger_commit`, `rootpulse_query_commit`) with full JSON schemas.
- **5th gossip event**: `GossipEvent::RootpulseCommit` emitted on each provenance commit — announces ledger head to swarmVine mesh for data availability.
- **Wire alias**: `ledger.append` normalizes to `rootpulse.ledger_commit` (biomeOS graph step convention).
- **45 new tests**: Wire-level integration tests (`tests_rootpulse.rs`) covering basic commit, explicit committer, invalid inputs, alias resolution, query on empty/populated spines, limit handling, index incrementing, niche presence.
- **Metrics**: 1,865 tests, 223 source files, 55 JSON-RPC methods, 20 domains, 5 gossip events. All checks clean (fmt + clippy + doc + test).

### Changed (August 10, 2026 — Wave 157g: Deep Debt — Test File Refactoring)

- **Test file splits (>800L → <800L)**: `certificate_tests.rs` (807L) split into core lifecycle tests (409L) + `certificate_tests_provenance.rs` (398L: provenance proofs, semantic verification, history, batch). `service_tests.rs` (827L) split into core operations (654L) + `service_tests_spine_status.rs` (172L: spine status RPC tests). All source files now under 800L soft limit. **1,820 tests (unchanged).**
- **Deep debt audit**: Zero remaining TODOs/FIXMEs/HACKs. Zero unsafe code (`#![forbid(unsafe_code)]`). Zero mocks in production (all `#[cfg(test)]` or `#[cfg(feature = "testing")]` gated). All `let _ =` patterns in production code are justified (shutdown channels, temp file cleanup, side-effect-only calls). All `#[expect(dead_code)]` annotations justified (3 BTSP wire protocol fields). `Vec<u8>` usage correct (serde visitor signatures, protocol buffers, conversion to `ByteBuffer`). `Did`/`Arc` clones are cheap. Largest source file: 753L (test file).

### Changed (August 10, 2026 — Wave 157g: G72 Dependency Pandemic)

- **G72 Tier 1 — `url` crate excised**: Single `url::Url::parse().port()` usage replaced with manual parsing. Removes `url` + entire ICU transitive chain (icu_collections, icu_normalizer, icu_properties, idna, idna_adapter) from default `loam-spine-core` build. Still available transitively when `discovery-http` feature enables `ureq`.
- **G72 Tier 1 — `chacha20poly1305` 0.10 → 0.11**: Eliminates duplicate `cpufeatures` (v0.2 + v0.3 → v0.3 only) and duplicate `crypto-common` (v0.1 + v0.2 → v0.2 only). Entire RustCrypto stack now unified on `crypto-common v0.2`, `rand_core v0.10`. `Nonce::from_slice` deprecation fixed (→ `Nonce::from` / `TryFrom`).
- **G72 audit**: tokio already lean (8 features, NOT `["full"]`). `tokio::sync::RwLock` usages all legitimate (held across `.await`). Zero dead workspace deps. Remaining duplicate versions are transitive (rand v0.8/v0.9 from tarpc/proptest, syn v2/v3 from clap/serde — unfixable without upstream).

### Changed (August 10, 2026 — Wave 157e: Gossip Injection + Deep Debt)

- **Gossip injection for swarmVine**: New `gossip` module (`gossip.rs`, 305 LOC) defines loamSpine's event vocabulary for the ecosystem gossip mesh. `GossipEvent` enum with 4 data-domain events: `CasHave` (entry appended), `BraidHead` (braid committed), `SpineSealed` (finality), `AnchorPublished` (chain proof). `GossipEmitter` connects to swarmVine via `gossip.inject` JSON-RPC over UDS. Fire-and-forget — gossip failures never block spine operations.
- **Gossip hooks wired**: `persist_tip` emits `CasHave` on every entry append (all 18 call sites covered). `seal_spine` emits `SpineSealed`. `anchor_to_public_chain` emits `AnchorPublished`. `commit_braid` emits `BraidHead`. `GossipHandle` (`Option<Arc<GossipEmitter>>`) added to `LoamSpineService`, `None` in standalone/test mode.
- **Capability registry updated**: 4 gossip injection points documented in `capability_registry.toml` with topic, key format, and trigger. `consumed.gossip` added for swarmVine dependency.
- **`AnchorTarget::chain_name()`**: New method on `AnchorTarget` enum for human-readable chain/system names in gossip and logging.
- **Deep debt — SyncEngine IPC consolidation**: `SyncEngine::rpc_call` (95 LOC of hand-rolled length-prefixed JSON-RPC) replaced with 20-line wrapper around shared `length_prefixed_rpc_call` helper. 62 net lines eliminated.
- **10 new tests**: gossip event topic, key format (4 event types), JSON serialization, serde skip_serializing_if, emitter request ID, chain name roundtrip. **1,820 tests total.**

### Changed (August 9, 2026 — Wave 157a: Vertebrate Evolution Self-Audit)

- **RPC self-audit**: 54/54 JSON-RPC methods verified against `capability_registry.toml`. Zero phantom APIs, zero missing implementations. Fixed `domains.waypoint` → `domains.slice` naming inconsistency.
- **Vertebrate abstraction — `persist_tip`**: New `LoamSpineService::persist_tip()` helper extracts the canonical post-append sequence (tip entry → save entry → save spine) used in 18 call sites across 8 service modules (`mod.rs`, `integration.rs`, `waypoint.rs`, `anchor.rs`, `trust_ledger.rs`, `bond_ledger.rs`, `certificate.rs`, `certificate_loan.rs`, `certificate_escrow.rs`).
- **Vertebrate abstraction — attestation IPC**: `DiscoveredAttestationProvider::jsonrpc_call` consolidated from 40 lines of hand-rolled NDJSON framing to shared `ndjson_rpc_call` helper.
- **Signing path verified**: `JsonRpcCryptoSigner` → `crypto.sign_ed25519` via capability-discovered UDS. Ready for bearDog P0-A rebuild.
- **Cross-focus audit**: No misplaced service logic. All trust, signing, braid operations are client/consumer patterns. BTSP client HMAC is documented bootstrap workaround. Zero production mocks.

### Changed (August 7, 2026 — Wave 157a: G68 Platform Substrate + Deep Debt)

- **G68 L1 platform abstraction**: New `platform` module in `loam-spine-core` with `create_link()` / `remove_link()`. Unix uses `std::os::unix::fs::symlink`, Windows uses `std::os::windows::fs::symlink_file`, other platforms return `Unsupported`. `main.rs` migrated from raw `std::os::unix::fs::symlink` to `platform::create_link` — no primal binary imports raw OS modules.
- **G68 L2 platform access**: `PlatformAccess` enum (`Executable`, `ReadOnly`, `ReadWrite`) + `set_executable()` / `is_executable()`. Unix uses mode bits, Windows uses readonly flag. All `PermissionsExt` usage in test files (`cli_signer_integration.rs`, `cli_signer_tests_integration.rs`) replaced with `platform::set_executable()` / `platform::is_executable()`. Zero raw `std::os::unix::fs::PermissionsExt` outside the platform layer.
- **Error hygiene**: `LoamSpineService::get_certificate()` return type evolved from `Option<Certificate>` to `LoamSpineResult<Option<Certificate>>`. Storage errors now propagate instead of being silently swallowed via `.ok().flatten()`. All callers updated (2 production, ~25 test sites).
- **Constant drift fix**: Hardcoded `"loamspine"` in `socket.rs:158` replaced with `primal_names::SELF_ID`.
- **G68 audit verified**: L3 (device backends) — no `rustix`/`libc` usage; UDS module already `#[cfg(unix)]`-gated at module level. Signal handling already abstracted (Unix vs Windows). Transport layer (G66) already the gold standard for platform abstraction.
- **9 new tests**: `platform::fs` (4) — create/remove link, dangling link, nonexistent removal, overwrite-after-remove. `platform::access` (5) — set/check executable, readonly cycle, nonexistent error, variant equality, apply executable. **1,796 tests total.**
- **Deep debt verified**: Zero TODOs/FIXMEs/HACKs, zero unsafe, zero production unwrap/expect. G3 dead_code annotations all documented with reasons. All 16 files >500L under 800L target.

### Changed (August 6, 2026 — Wave 156s: G66 Transport Abstraction)

- **G66 transport abstraction**: Eliminates silicon deism. Protocol negotiation (`try_negotiate`, `negotiate_client`) now generic over `AsyncRead + AsyncWrite + Unpin` — works on `UnixStream`, `TcpStream`, `TransportStream`, or any async byte pipe. `serve_tarpc_connection` also generic (removed `#[cfg(unix)]`).
- **`TransportListener`**: Server-side listener abstraction in `loam-spine-core`. `TransportListener::bind(&endpoint)` dispatches to UDS or TCP. `accept()` returns `TransportStream`. Symmetric to `connect_transport()`.
- **G65 tests evolved to TCP**: 5 protocol negotiation tests replaced with TCP-based equivalents (work on all platforms). 1 UDS roundtrip retained as `#[cfg(unix)]` regression guard. 3 new `TransportListener` tests (TCP accept, UDS accept, mesh relay error). **1,787 tests total.**
- **Zero unconditional `UnixStream` in production**: The last silicon deism hotspot (`protocol_negotiation.rs`) is now transport-agnostic. All `#[cfg(unix)]` lives in the transport layer.

### Changed (August 6, 2026 — Wave 156p: G65 Protocol Negotiation)

- **G65 protocol negotiation**: Single-socket protocol selection replaces C2 dual-socket pattern. Client sends `PROTOCOLS: tarpc,jsonrpc\n`, server selects best mutual match and responds `PROTOCOL: tarpc\n`. No negotiation = JSON-RPC (full backward compatibility). Implemented following rhizoCrypt reference (convergent evolution, no shared code).
- **`protocol_negotiation.rs`**: New module with `IpcProtocol` enum, `try_negotiate()` server function, `negotiate_client()` client function, `select_protocol()` algorithm, wire format parsing/formatting, and `NegotiationResult` enum (Tarpc/JsonRpc/NotNegotiation with leftover byte chaining).
- **`serve_tarpc_connection()`**: New function in `tarpc_server.rs` — serves tarpc via length-delimited + JSON serde framing on an already-negotiated `UnixStream`.
- **UDS handler restructured**: `handle_uds_connection()` now consumes genetics prefix before stream splitting (tarpc needs unsplit stream). G65 check (`P` byte) dispatches to `dispatch_g65()` which negotiates and routes to tarpc binary or JSON-RPC. `consume_genetics_prefix()` replaces `peek_first_protocol_byte()` for cleaner prefix handling on raw streams.
- **13 new tests**: 10 unit tests for protocol negotiation (wire roundtrip, selection, parsing, display, format, duplex negotiate tarpc, negotiate jsonrpc-only, not-negotiation passthrough, leftover bytes, oversized line). 3 updated UDS genetics-prefix tests adapted for new `consume_genetics_prefix()`. **1,783 tests total.**
- **tokio-util** added as workspace dependency for codec framing.

### Changed (August 6, 2026 — Wave 156n: tarpc Method Test Coverage + UDS E2E)

- **15 new tarpc tests**: All 13 G64 tarpc methods now have dedicated tarpc-path tests (list_spines, spine_status, list_entries, verify_certificate, certificate_lifecycle, certificate_history, trust_event_count, trust_query, negotiate_btsp, append_entry_batch, mint_certificate_batch, publish_anchor_batch, trust_anchor). tarpc UDS E2E test verifies real client→server round-trip over unix domain socket. Socket cleanup-on-drop test. **1,770 tests total.**

### Changed (August 6, 2026 — Wave 156j: C2 Dual-Socket Pattern — tarpc UDS Server)

- **C2 dual-socket pattern**: tarpc UDS server now binds alongside JSON-RPC UDS server. `loamspine.tarpc.sock` provides binary tarpc framing for sub-ms primal-to-primal composition. Socket path derived from JSON-RPC socket via `tarpc_socket_from_jsonrpc()`. Full lifecycle: cooperative shutdown, socket cleanup on drop.
- **Protocol negotiation unblocked**: `negotiate_protocol_from()` (pre-wired since G3) now discovers `.tarpc.sock` and escalates. Primals connecting to loamSpine get tarpc binary framing automatically.
- **3 new tests**: tarpc socket path derivation (basic, family-scoped, relative). **1,755 tests total.**
- **Deep debt verified**: Zero TODOs/FIXMEs/HACKs, zero unsafe, zero production unwrap/expect. Largest file 677L (main.rs), 827L (test). All checks clean.

### Changed (August 5, 2026 — Wave 156h: G64 Cephalization — tarpc Convergence)

- **tarpc trait expanded 24 → 37 methods**: Full domain-operation parity with JSON-RPC. Added: `list_spines`, `spine_status`, `append_entry_batch`, `list_entries`, `mint_certificate_batch`, `verify_certificate`, `certificate_lifecycle`, `certificate_history`, `publish_anchor_batch`, `trust_anchor`, `trust_query`, `trust_event_count`, `negotiate_btsp`. tarpc server delegates to the same service layer as JSON-RPC — identical behavior.
- **Remaining JSON-RPC-only**: 16 meta/diagnostic methods (auth.*, tools.*, identity.*, permanence.*, primal.announce, health.liveness/readiness, lifecycle.status, capabilities.list, btsp.capabilities) — these are diagnostic/conjugation-layer methods that don't benefit from binary framing.
- **G64 posture**: tarpc carries all performance-critical domain ops (spine, entry, certificate, proof, anchor, session, braid, bond, trust, BTSP). JSON-RPC remains for discovery bootstrap, external clients, and diagnostic surface.

### Changed (August 5, 2026 — Wave 156e: spine.status Observability + Doc Debt)

- **`spine.status` JSON-RPC method**: New observability endpoint — reports entry count, tip/genesis hashes, spine state, timestamps, and all associated sessions (session ID, Merkle root, vertex count, committer, entry index). Sessions returned most-recent-first. Full-stack: API types, RPC handler, dispatch, niche (53 methods), MCP tool, capability registry.
- **Broken doc link fixes**: `append_entry_batch_with` (stale ref removed), `CertificateHistory::from_certificate_and_entries` (full path added).
- **5 new tests**: spine_status basic info, session reporting, not-found, sealed state, multi-session ordering. **1,752 tests total.**
- **Doc alignment**: All counts updated (52→53 methods, 1,747→1,752 tests) across README, STATUS, CONTEXT, CONTRIBUTING, sporeprint.

### Changed (August 4, 2026 — Wave 155u: Deep Debt + Niche Completeness + MCP Batch Tools)

- **BTSP doc evolution**: Module docs evolved from bearDog-centric to capability-agnostic Tower/custodian terminology — `btsp_client.rs`, `btsp/mod.rs`, `btsp/handshake.rs`. Error messages updated to reference canonical env vars.
- **UID cache**: `linux_run_user_biomeos()` now caches `/proc/self/status` UID via `OnceLock` — eliminates repeated blocking filesystem reads from async contexts.
- **Deep debt audit complete**: Clone density (Did=Arc\<str\>, O(1)), LazyLock clones (cold-path justified), Vec\<u8\> on wire (immediately consumed), dead_code expects (G3 Phase 0 justified), mocks (all cfg(test)-gated), hardcoding (none in production), unsafe (zero, forbid) — all reviewed and confirmed optimal.
- **Semantic mapping completeness**: `SEMANTIC_MAPPINGS` expanded from 33 to 52 entries — every method in `METHODS` now has an orchestrator-routable semantic mapping. Added batch ops (`append_entry_batch`, `mint_certificate_batch`), certificate introspection (`verify_certificate`, `certificate_lifecycle`, `certificate_history`), listing ops (`list_spines`, `list_entries`), infrastructure probes (`health_liveness`, `health_readiness`, `lifecycle_status`), auth introspection (`auth_check`, `auth_mode`, `auth_peer_info`), BTSP (`btsp_negotiate`, `btsp_capabilities`), and permanence compat layer (4 methods).
- **Cost estimate completeness**: `COST_ESTIMATES` expanded from 32 to 52 entries — every method now has scheduling hints. Batch ops: `entry.append_batch` 10ms, `certificate.mint_batch` 15ms (amortized I/O). `session.dehydrate` 3ms added.
- **MCP batch tool exposure**: `entry_append_batch` and `certificate_mint_batch` MCP tool definitions added — AI agents can discover and invoke batch operations via `tools/list` and `tools/call`.
- **Doc alignment**: README badge 48→52 methods. STATUS.md method/operation counts aligned. CONTEXT.md method list includes batch + certificate introspection. sporeprint validation summary refreshed.
- 1,747 tests, 211 source files, 52 JSON-RPC methods, all checks clean.

### Changed (August 3, 2026 — Wave 155n: G31 Batch Provenance Pipeline)

- **Batch entry append**: `entry.append_batch` JSON-RPC method — append N entries to a spine in one RPC call. Amortizes spine lookup and persistence (1 read + 1 write vs N reads + N writes). Core `append_entry_batch()` creates entries sequentially from the spine's evolving state for correct chain indexing.
- **Batch certificate mint**: `certificate.mint_batch` JSON-RPC method — mint N certificates in one RPC call with same amortization. Core `mint_certificate_batch()` handles entry creation, certificate construction, and batch persistence.
- **G31 bulk ingestion target**: ~30 ms/object → batch reduces to ~3 ms/object amortized for large batches (38 datasets, PDB 220K structures).
- **CLI standardization**: `--bind` alias for `--bind-address` (biomeOS P2).
- 7 new tests (3 core batch, 2 API batch, 1 core empty batch, 1 CLI alias). 1,747 tests, 211 source files, 50 JSON-RPC methods.

### Changed (July 29, 2026 — Wave 155i: CLI Standardization + Deep Audit)

- **CLI bind flag standardization**: Added `--bind` as alias for `--bind-address`, enabling biomeOS composition lifecycle to uniformly start primals with `--bind`. Resolves P2 from NUCLEUS convergence audit.
- **Deep audit confirmed**: Zero production unwrap/expect, zero TODOs, zero files >800L, zero `#[allow]` directives in non-test code. All production files well under limits (largest: 670L `uds.rs`).
- 1 new test (`cli_parse_server_bind_alias`). 1,740 tests, 211 source files, all checks clean.

### Changed (July 28, 2026 — Wave 155f: Structural Extraction + Schema Evolution + BTSP Dedup)

- **Entry module extraction**: `EntryType` (21 variants), `AnchorTarget`, `SpineConfig`, `SpineType` extracted from `entry/mod.rs` (648L) into `entry/types.rs` (437L). Parent module reduced to 227L (Entry struct + methods only). All existing imports preserved via re-exports.
- **Schema orphan evolution**: `CertificateHistory`, `OwnershipRecord`, `LoanRecord` evolved from unused type definitions to populated, functional records. New `CertificateHistory::from_certificate_and_entries()` parses raw lifecycle entries into structured ownership/loan records with proper `AcquisitionType` tracking and loan correlation.
- **New JSON-RPC method**: `certificate.history` returns structured `CertificateHistoryResponse` with typed ownership records and loan records (48 total methods).
- **New service method**: `LoamSpineService::certificate_history()` builds structured history from raw entries.
- **BTSP handshake dedup**: `verify_and_complete` and `ndjson_verify_and_complete` consolidated — shared verify/negotiate/session-build logic extracted into `verify_and_negotiate()` with `AsyncErrorSender` trait for wire-format-specific error framing. Core handshake logic now single-sourced.
- **Deep debt audit**: Zero production `unwrap`/`expect` confirmed. Zero TODOs/FIXMEs. Zero files over 800L. Only 3 justified `#[expect(dead_code)]` (BTSP wire fields).
- 3 new tests (structured history core + loan tracking + API endpoint). 1,739 tests, 211 source files, all checks clean.

### Changed (July 27, 2026 — Wave 155b++: Deep Debt + Provenance Trio Convergence)

- **`CertificateManager` marked legacy**: Doc-level superseded notice added — `LoamSpineService` is the canonical async storage-backed API. `CertificateManager` will be removed in 0.10.
- **Clone density reduction**: Certificate loan/sublend/return paths deduped — `borrower` and `holder` clones consolidated via reordered assignments (3 fewer clones per loan lifecycle).
- **BTSP handshake move semantics**: `HandshakeComplete` fields moved into `BtspSession` instead of cloned — 4 fewer String allocations per connection (both length-prefixed and NDJSON paths).
- **BTSP env priority fix**: `BTSP_STRICT_MODE` now checked before deprecated `BEARDOG_UDS_REQUIRE_BTSP`. Deprecation warning logged on fallback.
- **Provenance Trio AAR**: Cross-primal convergence analysis for G3 (loamSpine + rhizoCrypt + sweetGrass) published to wateringHole with 8 action items and 4-phase convergence path.
- 1,736 tests, 210 source files, all checks clean.

### Changed (July 27, 2026 — Wave 155b+: G3 Verification Path + RPC Surface)

- **Semantic certificate verification**: `verify_certificate` evolved from storage-existence-only to semantic integrity checks — new `MintEntryValid` validates entry type + cert_id match, `OwnerConsistent` validates initial_owner matches minter. `ChainValid` now requires all semantic checks pass.
- **New JSON-RPC methods**: `certificate.verify` (returns progressive check results) and `certificate.lifecycle` (returns ordered lifecycle entries). Both protected by method gate.
- **Delegated minting builder**: `MintInfo::with_authority(MintingAuthority)` builder method for Nest Atomic G3 delegation path.
- **Wire-ready types**: `CertificateVerification` and `VerificationCheck` now derive `Serialize`/`Deserialize` for JSON-RPC transport. `certificate` module promoted to `pub` for cross-crate access.
- **mDNS observability**: `let _ = daemon.shutdown()` in 3 mDNS sites evolved to traced errors at trace level.
- 4 new tests (semantic verification checks + API service tests). 1,736 tests, 210 source files, all checks clean.

### Changed (July 27, 2026 — Wave 155b: G3 Readiness + Doc Accuracy)

- **Full certificate lifecycle E2E with seal**: New integration test covers mint → loan → return → transfer → seal → reject-on-sealed. Closes the last certificate lifecycle gap.
- **Dead code reasons aligned to G3**: All pre-wired discovery/protocol helpers updated from "strandGate deploy" to "Nest Atomic Phase 0 (G3)" to reflect current roadmap.
- **Configurable timeouts**: Inline `Duration::from_secs(5)` in health probes extracted to named `HEALTH_PROBE_TIMEOUT` constant. Attestation timeout now uses `DEFAULT_IPC_TIMEOUT`.
- **Doc accuracy pass**: "52-validation" → "20-phase, 44-method" benchScale; `#[allow]` claim corrected (2 justified tarpc module `#![allow]`); dead_code count corrected (3 BTSP wire fields).
- 1,732 tests, 210 source files, all checks clean.

### Changed (July 26, 2026 — Wave 151c: TransportEndpoint Compliance + Deep Debt)

- **TransportEndpoint compliance**: `sync/mod.rs` and `discovery/mod.rs` evolved from raw `TcpStream::connect` to `connect_transport(&TransportEndpoint)` — all outbound IPC now routes through platform-abstracted transport dispatch (UDS/TCP/mesh_relay).
- **New helper**: `endpoint_from_addr("host:port")` parses address strings into `TransportEndpoint::Tcp`.
- **Error visibility**: Discovery capability failures now log at debug level instead of being silently swallowed. Progress channel drops traced. TCP `set_nodelay` failures traced instead of `let _ =` ignored.
- **Dead code removal**: Stale `let _ = &request_line` borrow removed from HTTP server.
- **11 new tests**: `generate_aggregate_proof` Merkle tree coverage (5), `read_ndjson_stream_bounded` backpressure (2), `endpoint_from_addr` parsing (4).
- 1,731 tests, 210 source files, all checks clean.

### Changed (July 26, 2026 — Wave 151b: BTSP ClientHello Handshake)

- **BTSP client-side handshake**: 4-step `ClientHello` → `ServerHello` → `ChallengeResponse` → `HandshakeComplete` following songBird reference. Local HMAC-SHA256 challenge-response with family seed.
- **Outbound connection wiring**: Handshake wired into both `crypto_provider_call` (Tower signer) and `ProviderConn::connect` (BTSP provider relay). When `BEARDOG_UDS_REQUIRE_BTSP=1`, outbound connections to bearDog perform handshake before JSON-RPC.
- **Seed resolution fix**: Aligned to songBird standard (`FAMILY_SEED` → `BTSP_FAMILY_SEED` → `BEARDOG_FAMILY_SEED`).
- **New dependency**: `hmac 0.13` (digest 0.11 family, compatible with sha2 0.11).
- **5 new integration tests**: Mock bearDog server validates full handshake (success, rejection, no seed, error on hello, server disconnect).
- 1,723 tests, 210 source files, all checks clean.

### Changed (July 21, 2026 — Wave 150t: Health Probe Honesty + Entry Path Coverage)

- **Health probe evolution**: `readiness()` now wraps storage probe in 5-second timeout — returns `ready: false` when storage lock times out, instead of hardcoding `ready: true`. `health_check()` now returns `Unhealthy` with component detail on timeout, instead of hardcoding `Healthy`. Both methods now genuinely async.
- **Entry path test coverage**: 5 new tests for `prepare_entry`/`append_prepared_entry` error paths (tower-signing delegation path).
- **Health probe tests**: 4 new tests for readiness, liveness, permanence health, and detailed storage reporting.
- **Stale comment fix**: Cargo.toml `dns-srv` feature comment corrected — `hickory-resolver 0.26` is pure Rust.
- 1,711 tests, 208 source files, all checks clean.

### Changed (July 18, 2026 — Wave 149b: Dimensional Self-Audit + Test File Splits)

- **Self-audit at Wave 149b standard**: All 10 dimensions (clippy, fmt, debt, unsafe, file size, tests, prod unwrap, usability, socket naming, stale cleanup) assessed — all PASS.
- **Test file splits**: `chaos.rs` (783L) split to `chaos.rs` (525L, fault injection) + `chaos_stress.rs` (260L, stress/concurrency). `lifecycle_tests.rs` (779L) split to `lifecycle_tests.rs` (546L, core lifecycle) + `lifecycle_tests_heartbeat.rs` (230L, heartbeat/state). Max test file now 753L.
- **Fuzz safety**: `#![forbid(unsafe_code)]` added to all 3 fuzz targets for crate-root parity.
- **`--abstract` flag**: Now emits `warn!` about pre-wired status rather than silently accepting.
- 1,702 tests, 208 source files, all checks clean.

### Changed (July 16, 2026 — Wave 143b: Transport Endpoint Wiring + Test Coverage)

- **`TRANSPORT_ENDPOINT` functional dispatch**: `main.rs` now uses injected `TransportEndpoint` to drive server startup — UDS path override, TCP host:port and bind address from injected endpoint. Previously was log-only.
- **Test file split**: `service_tests.rs` (789L → 3 modules): `service_tests.rs` (core spine/cert/proof 388L), `service_tests_integration.rs` (`permanent_storage.*`/`commit_session` 270L), `service_tests_btsp.rs` (negotiate/key-derivation 111L).
- **Framing edge-case tests**: 7 new tests — zero-length length-prefixed frame, server disconnect during read, NDJSON string result type, UDS roundtrip for NDJSON and length-prefixed protocols.
- 1,702 tests, 206 source files, all checks clean.

### Changed (July 16, 2026 — Wave 142b: Silicon Atheism Phase 2 + Deep Debt)

- **Phase 2 transport abstraction**: `TransportStream` enum (UDS/TCP) + `connect_transport()` dispatch + NDJSON and length-prefixed framing helpers (`transport/stream.rs`, `transport/framing.rs`). All outbound IPC clients (`provider_client.rs`, `crypto_provider.rs`, `neural_api.rs`, `neural_api/mod.rs`) migrated from raw `#[cfg(unix)] UnixStream` to `TransportEndpoint`-based dispatch. Generic server code un-gated.
- **`base64` crate migration**: Custom 40-line hand-rolled `base64_decode` replaced with workspace `base64` crate (stricter: rejects newlines, requires padding).
- **Async filesystem hygiene**: All blocking `std::fs` calls in async functions wrapped in `tokio::task::spawn_blocking` — `uds.rs` startup, `main.rs` PID file, symlink creation/removal, shutdown cleanup.
- **Clone reduction**: 4 gratuitous `.clone()` eliminated in `integration.rs` (move semantics for `committer`, `owner` extraction after save) and `handshake.rs` (build `BtspSession` once, borrow fields for `HandshakeComplete`).
- **Doc drift**: Production comments referencing `biomeOS` → generic "orchestrator". `trust_ledger.rs` removed external primal name.
- 1,697 tests, 204 source files, all checks clean.

### Changed (July 15, 2026 — Wave 141a: Cross-Architecture Adoption + Deep Debt Sweep)

- **Cross-architecture**: All Unix-specific IPC (`UnixStream`, `tokio::signal::unix`) gated behind `#[cfg(unix)]` with non-Unix error stubs. `cargo check --target x86_64-pc-windows-gnu` clean (0 errors, 0 warnings).
- **Integration test refactor**: `integration_tests.rs` (1,002L) split into 3 domain modules: `spine_ops` (295L), `slice_mgr` (245L), `provenance` (451L). Source files 199 → 202.
- **BearDog deprecation**: `BEARDOG_FAMILY_SEED` and `BEARDOG_SOCKET` env aliases emit `tracing::warn` at runtime.
- **Clone reduction**: `certificate_loan.rs` uses `active_loan.take()` instead of deep clones.
- 1,684 tests → 1,696 tests, 202 → 204 source files.

### Changed (June 28, 2026 — Wave 128b: Evolution Audit + Branch Coverage Push)

- **Evolution audit**: Full sweep against large files, unsafe, hardcoding, mocks, blocking I/O, external deps, clone patterns.
- **Branch coverage**: 15 new tests targeting under-covered branches (normalize_method, AuthMode, parse_response, discovery_cache, anchor_batch, verify_anchor, get_attribution).
- **Workspace lints**: `todo`/`unimplemented` denied, `rust-version = "1.85"` added.

### Changed (June 28, 2026 — Wave 128: Convergence)

- **Provenance depth**: `ProvenanceLink.depth` field for Nest provenance depth tracking (5+ links). Sorts by timestamp/index, assigns depth. Matches `PublicChainAnchor` and `CertificateMint` in provenance chain.
- **BearDog → generic**: BTSP provider terminology cleaned across production doc comments.
- **Coverage**: 11 new env_resolution tests, 4 new crypto_provider tests.

### Changed (June 20, 2026 — Coverage Push & Config Refresh)

- 31 new tests targeting lowest-coverage files (btsp/frame, provider_client, proof, types).
- Deploy graph refreshed to 47 methods. benchScale bare health validation added.
- Coverage: 92.26% line / 89.50% branch / 92.56% region.

### Changed (June 19, 2026 — Deep Debt Audit & Evolution Pass)

- **Clippy clean (14 errors → 0)**: `duration_suboptimal_units` (7 sites — `from_hours`/`from_secs`), `map_unwrap_or` (6 sites — `map_or`/`is_ok_and`), `unnecessary_trailing_comma` (1), unfulfilled `#[expect]` (2 — cfg-gated on feature/test).
- **`std::sync::RwLock` → `tokio::sync::watch`**: `LoamSpineJsonRpc` lifecycle state migrated from `Arc<std::sync::RwLock<String>>` (synchronous read in async dispatch) to `tokio::sync::watch` channel. Eliminates potential Tokio worker blocking, poison-proof, correct "latest value" semantics.
- **Blocking I/O wrapped in `spawn_blocking`**: `CliSigner::sign` and `CliVerifier::verify` (`std::fs::*`, `Command::output()`) now execute on Tokio's blocking threadpool via `spawn_blocking`. No longer stalls async workers.
- **Zero `#[allow]` in production**: Last `#[allow(clippy::unwrap_used)]` at `uds.rs:531` evolved to `#[expect(clippy::unwrap_used, reason)]`. All lint suppressions now use `#[expect]` or `#[cfg_attr]`-gated `#[expect]`.
- **Retry helper deduplication**: 5 near-identical retry wrappers in `ResilientDiscoveryClient` consolidated into shared `resilient()` generic method.
- **Certificate escrow clone reduction**: 4 redundant `.clone()` calls eliminated via move semantics in `hold_certificate` and `release_certificate`.
- **cargo fmt**: 4 whitespace diffs resolved.
- **Coverage maintained**: 91.58% line / 89.10% branch / 91.89% region. 1,623 tests, all passing.

### Added (June 16, 2026 — Wave 114: Genetics-Layer Eukaryotic Model)

- **Full genetics signal acceptance**: Evolved from `[0xEC, 0x01]` only to all three eukaryotic genetics signals (`0xEC` riboCipher clear, `0xED` mito-beacon, `0xEE` nuclear sealed). Any byte in `0xEC..=0xEE` + version byte is stripped as a 2-byte prefix. Structured tracing logs signal name and version.
- **3 new tests**: mito-beacon prefix strip, nuclear-sealed prefix strip, non-genetics boundary check (0xEB not stripped).

### Added (June 14, 2026 — Wave 113: Health + riboCipher)

- **Bare `health` JSON-RPC method**: Returns `{status: "ok", primal: "loamspine", version}`. Satisfies guideStone amendment for universal primal health probes. Classified as Public in MethodGate (no auth required).
- **riboCipher `[0xEC, 0x01]` prefix acceptance**: UDS connections may begin with the 2-byte riboCipher signal. Detected, stripped, then normal protocol detection proceeds. Ecosystem-aware clients can signal without breaking plain JSON-RPC callers.
- **4 new tests**: bare health dispatch, riboCipher prefix strip, riboCipher passthrough, riboCipher prefix-only EOF.

### Changed (June 8, 2026 — Idiomatic Evolution)

- **BTSP session key decode**: `Option<&String>` → `Option<&str>` (last `&String` anti-pattern eliminated). Callers evolved from `.as_ref()` to `.as_deref()`.

### Added (June 8, 2026 — Wave 101: Transport Endpoint Adoption)

- **`TransportEndpoint`**: Local wire-compatible implementation of sourDough's `TransportEndpoint` standard (`#[serde(tag = "transport")]` — `uds`, `tcp`, `mesh_relay` variants). No cross-primal dependency — the wire format is the contract.
- **`TRANSPORT_ENDPOINT` env acceptance**: `main.rs` parses and logs launcher-injected transport on startup. Phase 1 (accept + log); Phase 2 (outbound routing) follows when `ipc.resolve` is available.
- **`parse_transport_endpoint()`**: JSON parsing helper + `TRANSPORT_ENDPOINT_ENV` constant.
- 14 new tests (roundtrip, wire-compat with sourDough format, `is_local`, Display, env parsing). 1,614 tests total, 199 source files.

### Added (June 5, 2026 — Wave 78 Parity: Capability Registry)

- **`config/capability_registry.toml`**: Machine-readable biomeOS-compatible capability overlay. 19 domains, 47 operations with `depends_on`/`cost`/`stability` metadata, 6 consumed capabilities. Follows sweetGrass/biomeOS/petalTongue convention.

### Added (June 4, 2026 — Trust Ledger IPC: bearDog Cross-Gate Trust Wiring)

- **`trust.anchor`**: Anchor cross-gate trust events (KeyExchange, TrustIssuerRegistration, TokenVerificationCrossGate) as permanent ledger entries on a dedicated trust spine.
- **`trust.query`**: Query trust events by gate DID across all roles.
- **`trust.event_count`**: Return number of anchored trust events.
- **`"trust"` domain**: Added to niche domains, NeuralAPI, MCP tools, resource estimates, dependency graph.
- **Lint evolution**: Last 2 `#[allow(` → `#[expect(`. Zero `#[allow(` remaining.
- 17 new tests (core trust_ledger + JSON-RPC integration). 1,600 tests total, 198 source files.

### Changed (June 3, 2026 — Deep Debt: Lint Evolution, Test Cohesion, Clone Audit)

- **Lint evolution**: `#[allow(dead_code)]` on `DispatchOutcome::is_ok` evolved to `#[cfg_attr(not(test), expect(dead_code))]`.
- **Smart-split**: `entry_tests.rs` 845→639L. Cross-gate trust tests → `entry_tests_trust.rs` (213L).
- **Clone audit**: High-clone files confirmed test-only or O(1) Arc clones.

### Added (June 3, 2026 — Wave 76 Parity Sprint: Cross-Gate Trust Entry Schema)

- **`EntryType::KeyExchange`**: Ed25519 key exchange between two gates.
- **`EntryType::TrustIssuerRegistration`**: Trust issuer registration with scope and capabilities.
- **`EntryType::TokenVerificationCrossGate`**: Cross-gate token verification event.
- All three in `"trust"` domain, excluded from waypoint spines.
- 9 new tests (domain, waypoint, serde roundtrips).

### Changed (June 2, 2026 — Evolution: Readiness Diagnostics, Attribution, Auth Peer Info)

- **Readiness probe**: Exercises storage read and reports spine count.
- **`get_attribution`**: Collects `SessionCommit` committers as contributors.
- **`auth.peer_info`**: Reports auth mode and transport type.
- **`btsp_sessions_count()`**: New accessor on `LoamSpineRpcService`.

### Changed (June 2, 2026 — Evolution: Seal Reason, Discovery Enforcement, Permanence Diagnostics)

- **`spine.seal` reason field**: `SealSpineRequest` accepts optional `reason` for seal provenance.
- **`all_required_available()`**: Checks signer + verifier registration instead of always `true`.
- **`permanence.health_check`**: Returns structured JSON with `spine_count`, `entry_count`, `uptime_s`.

### Changed (June 2, 2026 — Evolution: Discovery Transport, Lifecycle State, Waypoint & Verify Semantics)

- **Discovery transport wiring**: Service binary enables `tower-atomic` + `discovery-http` features; NeuralAPI UDS transport and HTTP fallback available for production discovery.
- **`lifecycle.status` state handle**: Reads from shared `Arc<RwLock<String>>` instead of hardcoded `"running"`. `service_state_handle()` API for lifecycle integration.
- **`slice.checkout` hash fix**: Returns checkout entry hash (tip) instead of anchor entry hash.
- **`permanence.verify_commit`**: Verifies entry type is `SessionCommit` or `BraidCommit`, not just existence.
- **NeuralAPI private module fix**: `NeuralApiTransport` uses public re-export path.
- **Test count**: 1,573 (43 transport tests unlocked).

### Changed (June 2, 2026 — Evolution: Handler Fidelity, Error Transparency, Proof Verification)

- **`health.check` real uptime**: Service tracks `started_at` and reports actual uptime instead of hardcoded `0`.
- **Error transparency**: `spine.get` and `entry.get` propagate storage errors instead of silently masking as "not found."
- **`braid.commit` real index**: Returns actual spine height after append instead of hardcoded `0`.
- **`InclusionProof::verify`**: Evolved from stub to proper Merkle path validation (entry hash integrity, path-to-tip, zero-hash rejection, cycle detection).

### Changed (June 2, 2026 — Deep Debt: Lint Parity, Visibility Tightening, Comment Hygiene)

- **`loam-spine-api` lint parity**: Added `#![deny(clippy::unwrap_used)]` and `#![deny(clippy::expect_used)]` — matches `loam-spine-core` enforcement.
- **Visibility tightening**: 4 `pub fn` manifest discovery functions → `pub(crate)` (no external callers). 3 injectable `_from` variants annotated `#[cfg_attr(not(test), expect(dead_code))]`.
- **Comment hygiene**: `transport/mod.rs` mock section comment corrected. `btsp/config.rs` doc comment updated.

### Changed (June 1, 2026 — Wave 67: strandGate Provenance Gate Ack)

- **Lint evolution**: 6 `#[allow(dead_code)]` evolved — 4 to `#[expect(dead_code)]` with strandGate deploy reasons, 2 transitively-reachable functions cleaned of unnecessary annotation. Compiler warns when entry points are wired.
- **Handoff lifecycle**: May 29 deep debt handoff archived; Wave 67 strandGate ack created.

### Changed (May 29, 2026 — Deep Debt: Test Cohesion, Dependency Hygiene, Pure Rust Default)

- **`jsonrpc/tests.rs` smart-split**: 876L → 5 domain modules (tests.rs 120L, tests_spine_entry 233L, tests_session 194L, tests_proof_anchor 155L, tests_wire_errors 195L).
- **Dead `anyhow` removed** from `loam-spine-api` (zero references).
- **`base64` hoisted** to workspace dependencies (was duplicated in core + api).
- **`dns-srv` made opt-in**: Default build is pure Rust (zero C). `hickory-resolver`/`ring` only enters when `dns-srv` feature enabled. DNS SRV tests feature-gated.

### Added (May 29, 2026 — Wave 60: Session Dehydration Upstream Target)

- **`session.dehydrate` JSON-RPC method**: Computes a blake3 content-addressed summary of a spine's uncommitted entries without modifying state. Read-only "prepare" step for rootPulse's dehydrate-sign-commit pipeline. Wired through JSON-RPC, tarpc, MCP `tools.list`, niche `METHODS`, `SEMANTIC_MAPPINGS`, and `capabilities.list` (session group: `["dehydrate", "commit"]`).
- **3 integration tests**: `dehydrate_session`, `dehydrate_then_commit` (full pipeline), `dehydrate_idempotent`.
- **benchScale Phase 7 updated**: `session.dehydrate` → `session.commit` flow with dehydrated hash.
- **DH-1 `/tmp` compliance confirmed**: Zero hardcoded `/tmp` in production Rust. Socket fallback uses `std::env::temp_dir()` behind dynamic XDG/`/run/user/{uid}` resolution.

### Changed (May 27, 2026 — Wave 55: Primal Self-Knowledge Enforcement)

- **BearDog coupling removed**: `BEARDOG_SOCKET` → `TOWER_SIGNER_SOCKET`, `BEARDOG_FAMILY_SEED` → `BTSP_FAMILY_SEED` (deprecated fallbacks preserved for backward compatibility). All doc comments reference capabilities ("tower signer") instead of primal names.
- **Placeholder DIDs replaced**: `did:key:unknown` → `Did::anonymous()` sentinel. `did:key:tower` → env-driven `TOWER_SIGNER_DID` with `Did::anonymous()` fallback.
- **Dead code removed**: `IntoByteBuffer` trait (unused). 8 `pub` items tightened to `pub(crate)`.
- **Lint hygiene**: `#[allow(clippy::unused_async)]` → `#[expect]` where stable across feature configurations.
- **Storage documentation aligned**: `Postgres`/`Rocksdb` variants marked "roadmap". `LoamSpineService` docs updated.

### Fixed (May 24, 2026 — Wave 47: Deployment Behavioral Convergence)

- **CRITICAL blocker resolved**: The reported "Tokio double-runtime crash" was a misdiagnosis. Root cause: `infra/plasmidBin/start_primal.sh` passes `serve` subcommand but loamSpine only accepts `server` — immediate CLI failure, not a runtime crash. The actual LS-03 tokio nested-runtime bug was fixed in v0.9.15 and structurally eliminated with mdns-sd migration in v0.9.16. Zero `Runtime::new()` or `block_on()` in production code.
- **plasmidBin launcher fix**: `start_primal.sh` updated: `serve` → `server` for loamSpine (also affects sweetGrass, rhizoCrypt).
- **`LOAMSPINE_DISCOVERY_ENABLED` env gate**: New env var (`0`/`false`/`no` = disabled). NUCLEUS compositions can skip infant discovery to eliminate unnecessary DNS/mDNS/registry probes at boot.
- **`lifecycle.status` standard compliance**: Added `uptime_s` field (elapsed seconds since handler creation). Response now matches DEPLOYMENT_BEHAVIOR_STANDARD shape: `{primal, version, status, uptime_s, auth_mode}`.
- **Pre-existing compliance confirmed**: `health.liveness` returns `{"status":"alive"}` (PASS), `--socket PATH` CLI flag (PASS), SIGTERM + SIGINT graceful shutdown via `SignalHandler` (PASS), UDS-first default (PASS).

### Changed (May 23, 2026 — Wave 43: Neural API `primal.announce` Adoption)

- **`primal.announce` outbound registration**: `register_with_neural_api()` now sends `primal.announce` (Wave 43 schema) instead of legacy `lifecycle.register`. Payload includes `socket`, semantic `capabilities` (`["anchor", "ledger", "permanence"]`), `signal_tiers` (`["nest"]`), `cost_hints`, `latency_estimates`, full `methods` array, and `pid`.
- **Inbound handler enriched**: `primal.announce` JSON-RPC handler now returns the same Wave 43 payload via `announce_payload()` — unified shape for both directions.
- **New constants**: `SIGNAL_TIERS`, `ANNOUNCE_CAPABILITIES`, `COST_HINTS`, `LATENCY_ESTIMATES` in `neural_api/mod.rs`.
- **Niche self-knowledge**: `primal.announce` added to `SEMANTIC_MAPPINGS` and `COST_ESTIMATES`.
- **Clippy fixes**: `#[must_use]` on `compute_merkle_root`, `is_multiple_of` modernization, `const fn` promotions, `# Errors` doc, `unused_async` suppression, unfulfilled lint expectation fixes.
- **4 new tests** (1,527 total): announce payload shape validation, Wave 43 field presence, constant consistency, outbound method name assertion.

### Added (May 20, 2026 — Public Chain Anchoring Architecture)

- **`anchor.publish_batch` method**: New RPC method for aggregate batch anchoring across multiple spines. Computes an aggregation Merkle tree from N spine state hashes, records a `PublicChainAnchor` entry on each spine with `aggregate_root` and `inclusion_proof` fields. One on-chain transaction covers all N results.
- **Aggregation Merkle tree**: New `generate_aggregate_proof` and `AggregateInclusionProof` in `proof.rs`. Public `compute_merkle_root` for building aggregate roots from spine state hashes. Blake3 binary Merkle tree, log2(N) proof depth.
- **`PublicChainAnchor` extension**: Added optional `aggregate_root: Option<ContentHash>` and `inclusion_proof: Option<AggregateInclusionProof>` fields. Backward-compatible — existing anchors default to `None`.
- **`anchor.verify` aggregate support**: Verification now checks aggregate inclusion proofs when present. Response includes `aggregate_verified: Option<bool>`.
- **`specs/ANCHORING_ARCHITECTURE.md`**: Comprehensive architecture spec — compression pipeline (GB → 32 bytes), gas economics (community pooling: $0.001/result on BTC), crypto-as-infrastructure stance, multi-chain strategy, `0x6563` namespace, aggregation pattern.
- **43 methods**: Added `anchor.publish_batch`; method gate classifies as Protected.
- **MCP tool**: `anchor_publish_batch` tool added to `tools/list` with schema and `mcp_tool_to_rpc` mapping.
- **Upstream propagation**: Updated `whitePaper/gen4/architecture/ANCHORING_PIPELINE.md` (aggregation economics, crypto stance, L2 strategy, implementation status table) and `gen4/economics/NOVEL_FERMENT_TRANSCRIPTS.md` (updated implementation status). Created `wateringHole/ANCHORING_STANDARD.md` — ecosystem-wide anchoring guidance for springs and primals.

### Added (May 19, 2026 — WS-2/WS-3: Cross-Spring Query + Public Timestamping)

- **`spine.list` method**: New RPC method listing all spine IDs in the store. Returns `{ spine_ids, count }`. Enables cross-spring enumeration for WS-2 (Cross-Spring Data Exchange).
- **`entry.list` method**: New RPC method listing entries in a spine with pagination (`start`/`limit`). Returns `{ entries, count, has_more }`. Enables cross-spring provenance queries for WS-2.
- **MCP tool coverage**: `spine_list` and `entry_list` tools added to MCP `tools/list` with `mcp_tool_to_rpc` mapping.
- **Public Timestamping exploration spec**: `specs/PUBLIC_TIMESTAMPING.md` — WS-3 analysis of RFC 3161 TSA, blockchain anchors, data commons, and hybrid approaches. Recommends RFC 3161 TSA + data commons hybrid (zero-cost, legally recognized, pure Rust via `sigstore-tsa`).
- **42 methods**: Added `spine.list` and `entry.list`; method gate classifies both as Protected.
- **Doc drift resolved**: `API_SPECIFICATION.md` updated with all 42 methods (was missing `anchor.*`, `bonding.ledger.*`, `auth.*`, `identity.get`). `DATA_MODEL.md` updated from stale `ExternalAnchor` type to implemented `PublicChainAnchor`.
- **3 new tests**: `spine_list_returns_empty_on_fresh_server`, `entry_list_returns_entries_for_populated_spine`, and method_gate coverage for new methods. Total: 1,523.

### Changed (May 18, 2026 — Stale Socket Cleanup)

- **TOCTOU-safe socket cleanup**: Pre-bind `remove_file` no longer checks `path.exists()` first — unconditional remove with `NotFound` silenced. Eliminates the race window between `exists()` and `remove_file()` per `STALE_SOCKET_CLEANUP_UPSTREAM_MAY18_2026.md`.
- **PID file**: `loamspine.pid` written alongside the socket after UDS bind succeeds. Enables instant liveness checks by consumers (`kill(pid, 0)`). Cleaned up on graceful shutdown.

### Added (May 17, 2026 — Wave 22: Stadial Gate Readiness)

- **`btsp.capabilities` handler**: New public method returning supported BTSP ciphers (`chacha20-poly1305`, `null`), HKDF algorithm, info labels, frame format, and provider model. Satisfies the stadial security checklist for BTSP capability discovery.
- **`primal.announce` handler**: New public method for self-registration — returns primal identity, version, domain, capability domain, full method list, and status. Satisfies the stadial discovery checklist.
- **`count` field in `capabilities.list`**: Response now includes `"count": N` alongside `capabilities` and `primal` per the Capability Wire Standard shape.
- **Stability tiers on all provided_capabilities**: Each capability group now carries a `"stability"` annotation (`stable`, `evolving`, or `compat`). 36 methods stable, 2 evolving (slice), 4 compat (permanence).
- **`ecobin_grade` in `identity.get`**: Response now includes `"ecobin_grade": "A+"`, `"edition": "2024"`, and `"capability_domain": "ledger"`.
- **BTSP security audit trail**: When `btsp_config` is active and a client sends plain JSON-RPC (no BTSP handshake), the server logs a security warning (auditable) while still allowing public methods (health probes, discovery) through.
- **Stadial readiness documentation**: STATUS.md now includes full universal checklist results, stability tier matrix, degradation behavior runbook, and downstream pairing table.
- **40 methods**: Added `btsp.capabilities` and `primal.announce`; method gate classifies both as Public.

### Changed (May 13, 2026 — GAP-36: Provenance Trio Wire Reconciliation)

- **Session aliases for ledger capability**: `session.create` → `spine.create` and `session.state`/`session.get`/`ledger.create`/`ledger.get`/`ledger.state` → `spine.get` now routed via `normalize_method`. Downstream Nest sweeps (healthSpring) calling `session.create`/`session.state` on the `ledger` capability now reach the correct handlers instead of receiving `-32601 method not found`.
- **`lifecycle.status` handler**: New public method returning primal name, version, status, and auth mode. Classified as Public in the JH-0 gate.
- **METHODS drift fixed**: Removed 4 methods from `METHODS`/`provided_capabilities`/MCP tools that were advertised but had no dispatch handler (`certificate.verify`, `certificate.lifecycle`, `slice.record_operation`, `slice.depart`). Added `btsp.negotiate` and `lifecycle.status` which were dispatched but not registered. 38 methods, all backed by live dispatch.
- **Capability registration aligned**: `CAPABILITIES` array now uses actual RPC names (`spine.get` not `spine.query`, `certificate.mint` not `certificate.issue`, `capabilities.list` not `capability.list`). `cost_estimates` key fixed from `capability.list` to `capabilities.list`. `operation_dependencies` pruned of references to unimplemented methods.

### Verified (May 11, 2026 — Stadial Gate: API Contract Reconciliation)

- **API contract mismatch — ALREADY RESOLVED**: primalSpring stadial audit flagged `session.commit` contract mismatch with RootPulse Phase 5. Verified all three resolution layers are in place: (1) method name aliases `commit.session`/`provenance.commit` → `session.commit` (since v0.9.16), (2) hex string acceptance for `session_hash` and all hash fields (Gap 9, May 5), (3) entry signing contract documented in API spec §3.4 (RP-5, May 7). Provenance trio pipeline (rhizoCrypt → loamSpine → sweetGrass) confirmed working via 10 integration tests including `full_provenance_trio_flow`. Both native (`session.commit` with explicit `spine_id`) and compat (`permanence.commit_session` with auto-create) paths verified. No code changes — verification only.

### Added (May 8, 2026 — JH-0 Method Gate Adoption)

- **JH-0 method gate**: Pre-dispatch access control for all JSON-RPC methods per `wateringHole/METHOD_GATE_STANDARD.md`. Methods classified as Public (`health.*`, `identity.get`, `capabilities.list`, `auth.*`, `tools.list`) or Protected (everything else). New `MethodGate` struct with `AuthMode::Permissive` (default, all allowed) and `AuthMode::Enforced` (protected methods return `-32001`).
- **`auth.check`**: Introspect whether a specific method is allowed under the current mode. Returns `{ method, access, allowed, mode }`.
- **`auth.mode`**: Returns the current auth mode and lists public method prefixes/names.
- **`auth.peer_info`**: Returns peer authentication status (currently `authenticated: false` — placeholder for future BTSP-authenticated peers).
- **`LOAMSPINE_AUTH_MODE` env var**: Set to `permissive` (default) or `enforced` to control method gate behavior at startup.
- **Error code `-32001`**: Unauthorized error when protected methods are called in enforced mode.
- **18 new tests**: 11 unit tests for classification/gate logic + 7 integration tests for auth methods through JSON-RPC dispatch. Total: 1,522.

### Changed (May 7, 2026 — RootPulse Audit Response: RP-2, RP-3, RP-5)

- **Entry signing contract documented (RP-5)**: `API_SPECIFICATION.md` §3.4 now explicitly documents that entry signing is internal (LoamSpine calls BearDog `crypto.sign_ed25519` when `BEARDOG_SOCKET` is set), callers do not provide signatures, `committer` format is DID string derived from spine owner, and the orchestrator does not need to handle signing. Resolves the RootPulse Phase 3/5 ambiguity about who signs what.
- **`spine.create` prerequisite documented (RP-2)**: `session.commit` examples now include explicit `spine.create` step and document `permanence.commit_session` as the auto-creating alternative. Resolves the RootPulse Phase 5 "missing spine" failure.
- **RP-3 (hex strings) already resolved**: Gap 9 (`d5ed0c6`, May 5) added hex string acceptance for all hash fields. biomeOS graph schemas can now send hex strings instead of `[u8; 32]` byte arrays.

### Changed (May 5, 2026 — Gap 9: Hex String Acceptance + Redundant Committer)

- **Hex string acceptance for all `ContentHash`/`EntryHash` fields**: JSON-RPC callers can now send `data_hash`, `merkle_root`, `entry_hash`, `session_hash`, and all other 32-byte hash fields as either the native JSON byte array (`[1,2,3,...,32]`) or a 64-character hex string (`"0102..."`, with optional `0x` prefix). Serialization is unchanged (byte array for JSON, bytes for MessagePack). Non-Rust callers no longer need to construct byte arrays. Custom `serde_content_hash` and `serde_opt_content_hash` deserialize modules in `loam-spine-core/src/types.rs` with `#[serde(deserialize_with)]` on all wire-facing hash fields across `Entry`, `EntryType` variants, API request/response types, temporal types, and proof types.
- **`AppendEntryRequest.committer` made optional**: The `committer` field was required but never read — `Entry.committer` is always derived from `spine.owner`. Now `Option<Did>` with `#[serde(default)]`. Old callers sending `committer` still work; new callers can omit it. No behavioral change.
- **14 new tests**: 9 serde hash unit tests (byte array, hex, `0x`-hex, mixed case, wrong length, invalid chars, null option, option byte array, option hex), 5 API wire tests (hex DataAnchor, hex session_hash, hex entry_hash, omitted committer, explicit committer backward compat). 1,504 total, all pass.

### Changed (May 3, 2026 — BTSP Phase 3 Transport Switch VERIFIED)

- **Phase 3 transport switch wired into UDS accept loop**: After `btsp.negotiate` returns `cipher: "chacha20-poly1305"`, the connection now enters `handle_encrypted_stream` — a frame-encrypted message loop using `read_encrypted_frame`/`write_encrypted_frame`. Previously, the negotiate handler returned the correct cipher but the accept loop fell through to plaintext. This was the audit's "ionic-bond-blocking" transport verification gap.
- **Post-handshake key registration**: Both NDJSON and length-prefixed BTSP handshake paths now call `register_btsp_session()` with the Tower-provided `handshake_key` immediately after authentication succeeds, feeding the application-layer `btsp.negotiate` handler.
- **Server-side key derivation**: `try_derive_phase3_keys()` extracts the server nonce from the JSON-RPC response and derives `SessionKeys` via HKDF-SHA256 (`is_server=true`), matching primalSpring's client-side derivation (`is_client=true`).
- **4 new tests** (`phase3_transport_switch_encrypted_roundtrip`, `phase3_multiple_encrypted_requests`, `phase3_no_key_stays_plaintext`, `phase3_negotiate_null_stays_plaintext`). 1,490 total, all pass.

### Changed (May 2, 2026 — BTSP Phase 3 FULL)

- **BTSP Phase 3 ChaCha20-Poly1305 AEAD**: Upgraded from null cipher to full encrypted framing. `btsp.negotiate` now returns `cipher: "chacha20-poly1305"` with a base64 server nonce when the Tower-provided handshake key is available (Pattern B — key from `BearDog` `btsp.session.verify` response). Falls back to `cipher: "null"` for covalent same-family bonds where BTSP was not authenticated. Resolves ionic-bond-blocking classification from `CRYPTO_CONSUMPTION_HIERARCHY.md`.
- **`btsp/phase3.rs`**: New module with `SessionKeys` (HKDF-SHA256 key derivation, ChaCha20-Poly1305 AEAD encrypt/decrypt), `generate_nonce()`, `read_encrypted_frame()` / `write_encrypted_frame()` async I/O helpers. Keys zeroed on drop via `zeroize`.
- **Tower-provided key acquisition (Pattern B)**: `SessionVerifyResult` now parses `session_key` from BearDog verify response. `BtspSession` carries `handshake_key: Option<[u8; 32]>`. Both length-prefixed and NDJSON handshake paths store the key. Ed25519 delegation stays with BearDog — only symmetric transport crypto (HKDF + AEAD) runs locally.
- **Session registry**: `LoamSpineRpcService` tracks BTSP sessions via `register_btsp_session()` / `get_btsp_handshake_key()` for Phase 3 negotiate dispatch.
- **New dependencies**: `chacha20poly1305 0.10`, `hkdf 0.13`, `sha2 0.11`, `zeroize 1.8.2`, `getrandom 0.4.2` — all RustCrypto pure Rust, pass `cargo deny check`, match primalSpring versions.
- **16 new tests** (12 Phase 3 unit: derivation, mirror, round-trip, tamper, wrong-key, short-frame, nonce, debug redaction, async frame; 3 service: keyed negotiate, unknown session fallback, interop; 1 JSON-RPC wire: keyed negotiate). 1,486 total, all pass.

### Changed (May 2, 2026 — btsp.negotiate handler + hickory fix)

- **BTSP Phase 3 `btsp.negotiate` handler**: New JSON-RPC method `btsp.negotiate` returns `cipher: "null"` (plaintext fallback). primalSpring Phase 3 clients can now negotiate cipher suites without getting `METHOD_NOT_FOUND`. 4 initial tests (2 service, 2 JSON-RPC wire).
- **Dependency security fix**: `hickory-proto` 0.26.0 → 0.26.1 (RUSTSEC-2026-0119), `hickory-net` 0.26.0 → 0.26.1 (RUSTSEC-2026-0120).

### Changed (April 30, 2026)

- **Self-contained provenance receipts**: `CommitSessionResponse` now echoes the full session binding (`session_id`, `merkle_root`, `vertex_count`, `committer`) alongside the ledger anchor (`spine_id`, `commit_hash`, `index`, `committed_at`). When Tower signing is enabled, `tower_signature` (base64 Ed25519) is included in the receipt. Downstream consumers (guideStone, composition scripts) can trace DAG-to-ledger computation provenance from the receipt alone without follow-up entry fetches. Resolves Phase 56c "provenance chain for guideStone receipts" gap.
- **`get_provenance_chain()` matches `SessionCommit`**: Provenance chain queries now recognize `SessionCommit` entries by `merkle_root`, returning relationship `committed-from`. Previously only `DataAnchor` and `BraidCommit` entries were matched.

### Changed (April 28, 2026)

- **Tower-signed ledger entries**: `entry.append` and `session.commit` now sign entries via BearDog `crypto.sign_ed25519` when `BEARDOG_SOCKET` is set, storing `tower_signature` (base64 Ed25519) and `tower_signature_alg` in entry metadata. Chain hash commits to the signed entry. Standalone mode (no `BEARDOG_SOCKET`) continues to produce unsigned entries. Follows NUCLEUS Two-Tier Crypto Model (`wateringHole/NUCLEUS_TWO_TIER_CRYPTO_MODEL.md`) — loamSpine is purpose `ledger`. New core methods: `prepare_entry()` + `append_prepared_entry()` enable signing between entry creation and chain append.
- **BTSP tunnel consumption**: Documented as evolution target per Two-Tier Crypto Model § BTSP: "no primal actively establishes persistent BTSP tunnels — this is the next evolution frontier." loamSpine declares BTSP consumed and completes the 4-step handshake but does not yet use tunnels for encrypted ledger replication. No other primal does either.
- 3 new tests (`test_tower_signed_entry_append`, `test_tower_signed_session_commit`, `test_unsigned_entry_when_no_tower_signer`). Test file refactoring: `service_tests.rs` (872→663L) and `tests_protocol_transport.rs` (837→662L) split by domain. Max `.rs` file now 783L. 1,509 total, all pass. Clippy + fmt clean.

### Changed (April 27, 2026)

- **PG-52 VERIFIED LIVE**: primalSpring convergence validation confirmed double-BufReader fix working in live composition. Trio lifecycle (`create → append → seal`) operational. Stale plasmidBin confirmed as root cause — rebuilt and reharvested (blake3 `6403449f...`).
- **Provenance receipt enrichment**: `CommitSessionResponse` now includes `spine_id` and `committed_at` timestamp alongside `commit_hash` and `index`. `LoamCommitRef` (core) likewise carries `committed_at`. This makes session commit responses self-contained provenance receipts for guideStone chain tracing. Backward-compatible (additive fields). Test assertions updated in service tests and provenance trio integration. API specification synchronized.
- **Remaining gap triage**: `ring` lockfile ghost — Cargo.lock v4 artifact, not compiled, banned in `deny.toml`. NestGate/loamSpine bond wiring — loamSpine side complete (`bonding.ledger.*` implemented), gap is upstream BearDog wire shape alignment.
- **PG-52: UDS trio lifecycle verified (spine.create / entry.append / spine.seal)**: Investigated primalSpring cross-spring convergence report (4 springs affected). Root cause: **stale plasmidBin binary** — current code handles all three methods correctly over UDS JSON-RPC. Fix: (1) Eliminated double-`BufReader` on post-BTSP paths — `handle_stream_buffered` accepts the existing `BufReader` directly instead of wrapping it in a second layer. (2) Added 3 UDS integration tests: persistent-connection lifecycle, BTSP-config coexistence, one-shot connection pattern (matching socat/nc composition scripts). 1,509 tests, all pass. **plasmidBin rebuild required** for deployed compositions to pick up PG-07/PG-33/PG-52 fixes.

### Changed (April 26, 2026)

- **Minor polish — primalSpring April 26 audit**: `ring` lockfile ghost entry in `KNOWN_ISSUES.md` tightened (hickory-proto's optional `dnssec-ring` feature; explicitly banned in `deny.toml`; never compiled). Computation provenance receipts documented as COVERED — existing `TrioCommitReceipt`, `PipelineResult`, `AnchorReceipt` surfaces cover the collectible composition pattern without new code.

### Changed (April 24, 2026)

- **BTSP connection lifecycle fix**: Refactored BearDog relay from per-call reconnection to a single persistent `ProviderConn` per handshake, per SOURDOUGH BTSP Relay Pattern §3. Removed `writer.shutdown()` that caused BearDog to drop responses during `btsp.session.verify` (race condition: `create` often succeeds but verify is slower and the EOF propagates before the response is written). Added 10-second read timeout to prevent indefinite hangs if the provider drops. Same `shutdown()` fix applied to `crypto_provider.rs`. Mock providers updated to handle multiple requests per connection. 1,503 tests, all pass.

### Changed (April 23, 2026)

- **BTSP Step 3→4 verification relay fixed**: All three BearDog relay calls (`btsp.session.create`, `btsp.session.verify`, `btsp.negotiate`) aligned with `beardog_types::btsp::rpc` contract. `create` now sends `family_seed` (base64-encoded from `FAMILY_SEED`/`BEARDOG_FAMILY_SEED` env) instead of `family_seed_ref: "env:..."` — challenge generated by BearDog, not loamSpine. `verify` uses `session_token`/`response`/`preferred_cipher` instead of `session_id`/`client_response`/`server_ephemeral_pub`/`challenge`. `negotiate` uses `session_token`/`cipher` instead of `session_id`/`preferred_cipher`/`bond_type`. Response types aligned: `SessionCreateResult.session_token`+`challenge`, `NegotiateResult.accepted`. `generate_challenge()` removed (BearDog is challenge authority). `resolve_family_seed()` added. 5 new tests. Same pattern as sweetGrass April 22 fix.

### Changed (April 22, 2026)

- **BTSP provider socket wired in static mode**: Restructured UDS accept loop to always peek the first byte (`BufReader::fill_buf`) and auto-detect wire format regardless of whether `btsp_config` is `Some`. Previously, static BTSP mode routed all connections to the binary length-prefixed path, making NDJSON BTSP unreachable when `BIOMEOS_FAMILY_ID` was set. Now: `{` → line-based (NDJSON BTSP or JSON-RPC), non-`{` → binary length-prefixed BTSP. Provider socket resolved from `btsp_config` first, falling back to `BTSP_PROVIDER_SOCKET` env var. Resolves primalSpring Phase 45b BTSP provider socket wiring gap.
- **`perform_server_handshake` split reader/writer**: Refactored from `<S: AsyncReadExt + AsyncWriteExt>` to `<R: AsyncReadExt, W: AsyncWriteExt>` (separate reader/writer), matching `perform_ndjson_server_handshake`'s design. Enables `BufReader` peek for wire-format detection before routing to the binary handshake.
- **2 new integration tests**: `uds_ndjson_btsp_through_static_config` (regression test for the exact bug — NDJSON handshake completes when btsp_config is Some), `uds_jsonrpc_with_static_btsp_config` (JSON-RPC still works with BTSP configured).
- **Deep debt audit clean**: All 10 dimensions pass: zero files >800L prod, zero `unsafe`, zero `todo!()`/`FIXME`/`HACK`, zero hardcoded primal names in prod, all mocks cfg-gated, `cargo deny` clean, 4 `#[allow]` justified (2× tarpc `wildcard_imports`, 2× feature-conditional `unused_async`), all `#[expect]` with `reason`, clippy zero warnings (default + all-features), `cargo fmt` clean. Lockfile refreshed. 1,499 tests.
- **`#[allow]` count reconciled**: README/STATUS corrected to 4 (2× tarpc `wildcard_imports` + 2× feature-conditional `unused_async`).

### Changed (April 21, 2026)

- **BTSP NDJSON wire-format alignment**: Added auto-detection of primalSpring-style BTSP handshake (`{"protocol":"btsp",...}\n`) in the UDS accept loop. When the first line of a connection contains `"protocol":"btsp"`, routes to the new `perform_ndjson_server_handshake` (newline-delimited JSON, session_id in ServerHello). Provider-delegated crypto preserved. Resolves primalSpring Phase 45b BTSP escalation gap for loamSpine. 12 new tests (wire types, NDJSON handshake full sequence, version mismatch, detection logic). Existing length-prefixed BTSP path unchanged.
- **Capability/path constant unification**: `"permanence"`/`"ledger"` string literals in `neural_api/mod.rs` replaced with `primal_names::LEGACY_DOMAIN`/`CAPABILITY_DOMAIN`. `"biomeos"` path segment in `network.rs` replaced with `primal_names::BIOMEOS_SOCKET_DIR`. Single source of truth for all identity/path constants.
- **`specs/ARCHITECTURE.md` storage layer updated**: Stale SQLite/sled/RocksDB references replaced with current redb + in-memory backends.

### Changed (April 20, 2026)

- **Socket naming convention aligned**: Primary socket changed from `permanence.sock` to `loamspine.sock` (and `loamspine-{FAMILY_ID}.sock` with family), following the ecosystem `{primal}-{FAMILY_ID}.sock` convention. `permanence.sock` is now a legacy backward-compat symlink. `ledger.sock` capability symlink unchanged. Fixes `discover_by_capability("ledger")` failure reported by primalSpring Phase 45.
- **`"ledger"` added to CAPABILITIES**: NeuralAPI registration now advertises `"ledger"` alongside `"permanence"`, enabling capability-based discovery by ecosystem deploy graphs.
- **mdns-sd `ResolvedService` API fix**: Updated `resolved_to_discovered` and `mdns_discover_service_impl` to use `ResolvedService` field access (`.port`, `.addresses`) instead of `ServiceInfo` getters, fixing compile error with `--all-features`.
- **mdns 3.0 → mdns-sd 0.19**: Replaced `mdns` crate (which depended on `async-std`) with `mdns-sd` (pure Rust, manages own daemon thread, async-compatible via flume channels). Eliminates `async-std`, `net2`, `proc-macro-error` from dependency tree. 3 RUSTSEC advisories removed from `deny.toml`.
- **PG-33 / GAP-07 startup panic structurally eliminated**: The "block_on inside async runtime" crash is no longer possible — `mdns-sd` never enters a tokio runtime context. Unblocks ludoSpring exp095.
- **Self-knowledge doc comments**: Final `biomeOS` / primal-name references in comments genericized (trio_types.rs, main.rs).
- **`ServerError::Bind` structured error**: Evolved from `Bind(String)` to `Bind { context: String, #[source] source: std::io::Error }` — preserves the underlying I/O error for introspection instead of stringifying it. All call sites in `jsonrpc/uds.rs`, `jsonrpc/server.rs`, and `tarpc_server.rs` updated.
- **`bond_ops.rs` error propagation**: Replaced manual `.map_err(|e| ApiError::Internal(e.to_string()))` with `?` operator leveraging the existing `From<LoamSpineError> for ApiError` impl — preserves structured error context.
- **`deny.toml` license cleanup**: Removed 5 stale license allowances (`ISC`, `Unicode-DFS-2016`, `MPL-2.0`, `AGPL-3.0`, `CDLA-Permissive-2.0`) that had no matching dependencies in the tree.

### Changed (April 15, 2026)

- **BTSP HandshakeComplete wire format fixed**: `HandshakeComplete` now includes `"status":"ok"` field required by primalSpring's wire protocol. Without this discriminator field, primalSpring could not identify the message as a successful completion and timed out waiting. Both length-prefixed and NDJSON handshake paths updated. 1 new wire-format assertion test (1,503 total). Resolves primalSpring Phase 45c "incomplete handshake" gap — `ledger` capability should now report PASS in guidestone.

### Security / Dependencies (April 16, 2026)

- **RUSTSEC-2025-0141 resolved**: Storage and backup serialization migrated from **`bincode` v1** to **`rmp-serde` (MessagePack)** — the advisory no longer applies to this codebase.
- **Self-knowledge doc comments**: Remaining **biomeOS**-specific references in **production** doc comments genericized (**29 → 0**), improving compliance with primal self-knowledge conventions.

### Added
- **Capability Wire Standard L2/L3**: `capabilities.list` response reshaped per Capability Wire Standard v1.0. `methods` promoted from array of objects to flat string array (primary biomeOS routing signal). `provided_capabilities` grouping added for structured routing (9 domain groups). `consumed_capabilities` declared for composition completeness validation. All 32 callable methods now advertised in `methods` (previously 24, missing health/permanence/tools/identity).
- **`identity.get` JSON-RPC method**: Returns `{primal, version, domain, license}` per Wire Standard L2. Cached via `OnceLock`.
- **`identity_get` MCP tool**: AI agents can query primal identity via MCP `tools/call`.
- **3 new tests**: `identity_response_fields`, `identity_get_method`, `uds_identity_get_wire_format`.
- **musl-static deployment**: `.cargo/config.toml` defines `[target.x86_64-unknown-linux-musl]` and `[target.aarch64-unknown-linux-musl]` with `musl-gcc` linker, `+crt-static`, `-static`, `relocation-model=static`. `cargo build-x64` / `build-arm64` aliases. Binary: 4.3M, `ELF 64-bit, statically linked, stripped`.
- **`[profile.release]`**: `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true` — matches rhizoCrypt ecoBin release profile.

### Changed
- **Dockerfile**: Converted from `rust:slim` + `debian:bookworm-slim` (glibc) to `rust:1.87-slim` + `musl-tools` builder with `alpine:3.20` runtime. Now ecoBin-compliant musl-static.
- **Showcase**: `03-songbird-discovery/` archived to `fossilRecord/loamspine/showcase-songbird-apr2026/` (deprecated since v0.9.15). `04-inter-primal/` renumbered to `03-inter-primal/`.

### Added
- **Public chain anchor**: `EntryType::PublicChainAnchor` + `AnchorTarget` enum for external provenance verification. Anchors spine state hashes to any append-only ledger (Bitcoin, Ethereum, federated spines, data commons). LoamSpine records receipts only — actual chain submission is capability-discovered (`"chain-anchor"` primal).
- **JSON-RPC `anchor.publish` / `anchor.verify`**: Two new methods for recording and verifying public chain anchors, wired through both JSON-RPC and tarpc.
- **`public-anchoring` capability**: Advertised via capabilities registry, neural API, MCP tools, and niche self-knowledge.
- **`chain-anchor` consumed capability**: Optional external dependency for chain submission primals.
- **10 new anchor tests**: Entry serde roundtrip, domain classification, service method roundtrip, verify logic, JSON-RPC dispatch (publish + verify), anchor target serde, missing spine, non-anchor entry, latest anchor resolution.

### Changed
- **Inner/outer function pattern** for all env-dependent code paths — pure `resolve_*` / `_from` / `_with` inner functions with thin outer public APIs (`constants/network.rs`, `neural_api.rs`, infant discovery, `manifest.rs`, `cli_signer.rs`, `lifecycle.rs`).
- **`CliSigner::discover_binary_from`**: Pure discovery with explicit `signer_path` / `bins_dir` parameters (no hidden env reads in the testable core).
- **`DiscoveryConfig.env_overrides`**: `HashMap<String, String>` for test config injection without process env mutation.
- **Integration tests**: Dynamic port allocation via **`portpicker`** to avoid collisions under parallel runs.
- **Deterministic async timing**: Eight test sites now use `tokio::time::pause()` + `advance()` instead of wall-clock sleeps.
- **`DiscoveryClient.endpoint`**: `String` → `Arc<str>` for O(1) clone in resilient adapter retry loops.
- **`advertise_self` capabilities**: Hardcoded string literals replaced with `capabilities::identifiers::loamspine::ADVERTISED` (single source of truth).
- **`advertise_self` metadata**: Protocol identifiers and metadata values centralized in `constants::protocol` and `constants::metadata` modules.
- **`HealthStatus` caching**: Version string and capabilities vector cached with `OnceLock` via `cached_version()` / `cached_capabilities()`.
- **`HealthError` structured errors**: `check_health`/`check_readiness` evolved from `Result<_, String>` to `Result<_, HealthError>` with `thiserror`-derived `StorageUnavailable`/`DiscoveryUnavailable` variants.
- **JSON-RPC envelope zero-alloc**: `JsonRpcResponse.jsonrpc` evolved from `String` to `Cow<'static, str>`; `success()` promoted to `const fn`.
- **`OnceLock` for capability/MCP JSON**: `capability_list()` and `mcp_tools_list()` now return `&'static serde_json::Value` initialized once.
- **`as` casts evolved**: Remaining `as usize`/`as char`/`as u64` casts in production code replaced with `usize::from()`, `char::from()`, `u64::try_from()`.
- **`StorageResultExt` trait**: New extension trait on `Result<T, E: Display>` providing `.storage_err()` and `.storage_ctx("context")` methods, eliminating ~85 verbose `.map_err(|e| LoamSpineError::Storage(e.to_string()))` closures across `redb.rs`, `sled.rs`, and storage modules.
- **redb storage**: 54 `.to_string()` closures replaced with `StorageResultExt` methods (redb.rs: 628 → 512 lines).
- **sled storage**: 31 `.to_string()` closures replaced with `StorageResultExt` methods (sled.rs: 519 → 461 lines).
- **Test extraction**: Large production files refactored via `#[path]` test extraction:
  - `resilience.rs`: 789 → 421 lines (368 lines → `resilience_tests.rs`)
  - `proof.rs`: 759 → 384 lines (375 lines → `proof_tests.rs`)
  - `service/mod.rs` (API): 796 → 137 lines (659 lines → `service_tests.rs`)
  - `transport/neural_api.rs`: inline tests → `transport/neural_api_tests.rs` (328 lines extracted)

### Removed
- **`serial_test`** dependency — zero `#[serial]` attributes in the codebase (was 121).
- **`temp-env`** dependency — env injection for tests uses pure functions and `env_overrides` instead.

### Added
- **GAP-MATRIX-05 resolution**: 3 new UDS wire-format integration tests validating `health.liveness` and `capabilities.list` over Unix domain sockets — the exact path biomeOS Neural API uses to probe primals. Validates JSON-RPC 2.0 envelope, Semantic Method Naming Standard v2.1 liveness format (`{"status":"alive"}`), biomeOS-parseable capability structure (Format D: primal identity, string array, methods with domain/cost/deps, operation_dependencies DAG, cost_estimates), and legacy `capability.list` alias routing.
- **GAP-MATRIX-12 resolution**: Socket naming aligned to ecosystem `{primal}-{FAMILY_ID}.sock` convention — `loamspine.sock` / `loamspine-{family_id}.sock` as primary. `ledger.sock` capability symlink, `permanence.sock` legacy symlink for backward compat. `BIOMEOS_INSECURE` guard rejects conflicting `FAMILY_ID` + insecure mode. Socket cleanup on graceful shutdown. 12 new tests.

### Refactored
- **Smart module refactoring (14 large files)**: Prior: `types.rs` → `types/` directory. `error.rs` → `error/` directory. `neural_api.rs` → `neural_api/` directory. `infant_discovery/` cache extraction. `constants/network.rs` env_resolution extraction. `sync/mod.rs` streaming extraction. `jsonrpc/mod.rs` wire/server/dispatch split. `capabilities.rs` → `capabilities/` directory. Sprint 3: `certificate_tests.rs` (1,060 → 535 + 525 by domain). Test extraction from 6 production files: `service/waypoint.rs`, `service/infant_discovery.rs`, `constants/network.rs`, `trio_types.rs`, `types.rs`, `entry/mod.rs`. Max file: 711 lines (was 1,060).
- **mDNS service discovery stub evolved**: `try_mdns_discovery()` evolved from synchronous stub (always returned `None`) to async implementation via `mdns-sd` 0.19 (pure Rust daemon thread). Queries `_discovery._tcp.local.` on LAN. Feature-gated under `mdns`.
- **SQLite `StorageResultExt` migration**: All 3 SQLite modules (`entry.rs`, `certificate.rs`, `spine.rs`) evolved from `to_storage_err()` calls to `.storage_err()` / `.storage_ctx()` trait methods. Standalone `to_storage_err` function removed.
- **Parse helper extraction**: `integration_ops.rs` — 6 duplicated parse-and-map-err patterns extracted to `parse_uuid()`, `parse_content_hash()`, `bytes_to_hex()`.
- **Hardcoding removal**: "Songbird/Consul/etcd" literal in `niche.rs` → generic "service registry (mDNS / DNS-SRV / etcd)".
- **Deploy graph bump**: `graphs/loamspine_deploy.toml` 0.9.15 → 0.9.16 with `anchor.publish`/`anchor.verify` capabilities.

### Added
- **18 new tests**: 8 `DiscoveryCache` unit tests, 5 `certificate_loan` expired-return path tests, 5 tarpc server delegation tests.
- **Doc comments**: `sqlite/common.rs` functions and `serde_opt_bytes` module documented.

### Added (April 15–16, 2026)
- **Bond ledger persistence**: `bonding.ledger.store` / `bonding.ledger.retrieve` / `bonding.ledger.list` JSON-RPC methods implementing `STORAGE_WIRE_CONTRACT.md` for ionic bond state persistence. Dedicated append-only spine + in-memory `HashMap` index.
- **`JsonRpcCryptoSigner` / `JsonRpcCryptoVerifier`**: Production signing path implementing `crypto.sign_ed25519` / `crypto.verify_ed25519` JSON-RPC wire contract per `CRYPTO_WIRE_CONTRACT.md`. UDS NDJSON transport, `const fn` constructors, `base64` encoding. `CliSigner` remains as development fallback.
- **`BondLedgerRecord` entry type**: New `EntryType` variant with `bond_id` + opaque `data` payload.
- **`bond-ledger` capability group**: Advertised via capabilities registry, neural API, MCP tools, and niche self-knowledge.
- **5 new JSON-RPC methods**: `bonding.ledger.store`, `bonding.ledger.retrieve`, `bonding.ledger.list`, `slice.checkout`, `proof.verify_inclusion`.

### Changed (April 15–16, 2026)
- **Self-knowledge evolution**: ~50 hardcoded primal name references (BearDog, rhizoCrypt, sweetGrass, etc.) genericized to capability-based language throughout production code and docs.
- **BTSP config**: `DEFAULT_BTSP_PROVIDER_PREFIX` from `"beardog"` to `"btsp-provider"`. Removed `BEARDOG_SOCKET` env var fallback.
- **Niche `SIGNING` dependency**: Now references `crypto.sign_ed25519` / `crypto.verify_ed25519` wire methods.
- **Dependency notes**: `sled` (unmaintained), `mdns`/`async-std` (dual runtime) evolution paths documented in `Cargo.toml`. Storage/backup serialization uses **`rmp-serde`** (not `bincode` v1).

### Changed (April 16, 2026)
- **Stadial parity gate**: Removed **sled** and **SQLite** storage backends entirely (9 source files: 3 sled, 6 sqlite); default suite remains **1,442** tests (feature-gated sled/sqlite tests were never in the default count). Production storage is **redb** (default) + **memory** only.
- **`hickory-resolver`**: Upgraded **0.24 → 0.26** (drops `async-trait` from `hickory-proto`; `hickory-net` still carries it upstream).
- **Lockfile**: Eliminated transitive ghosts **sled**, **libsqlite3-sys**, **rusqlite**, **instant**, **fxhash**. Remaining upstream-only ghosts: **async-trait** (via `hickory-net` 0.26), **ring** (optional features, not default build).
- **`cargo deny`**: Bans and advisories both pass clean.
- **Dyn audit**: 72 total `dyn` usages — 28 in doc examples/comments, 37 `Pin<Box<dyn Future>>` for object safety, 7 `Arc<dyn Trait>` for finite-implementor traits; all non-blocking per stadial gate.

### Metrics
- Tests: **1,528** (all concurrent, ~3s, zero flaky)
- `#[serial]`: **0** (was 121)
- JSON-RPC methods: **43** (semantic naming)
- Source files: **189** `.rs` (+ 3 fuzz targets)
- Max file: **605** lines production; **787** max test file
- `#[allow]` in production: **4** (2× tarpc `wildcard_imports`, 2× feature-conditional `unused_async`)
- Clippy: **0** warnings (pedantic + nursery, `-D warnings`)
- Doc warnings: **0**
- `cargo deny check`: all pass
- Capability Wire Standard: **Full L3**
- benchScale: **51 validations** (43 methods, live TCP roundtrip)

## [0.9.15] - 2026-03-31

### Fixed
- **LS-03 startup panic**: Nested `tokio::runtime::Runtime::new()?.block_on()` in `infant_discovery.rs` replaced with `tokio::spawn` — resolves "Cannot start a runtime from within a runtime" crash that blocked the provenance trio pipeline.

### Added
- **`--port` flag**: UniBin-standard alias for `--jsonrpc-port` per ecosystem CLI convention.
- **85 new tests**: UDS server (start, accept, stale socket removal, directory creation, drop, shutdown), protocol-level JSON-RPC (method normalization, dispatch outcomes, `tools.call` routing, notification handling, batch edge cases, TCP server, response serialization), lifecycle (advertise_capabilities, heartbeat shutdown/degraded/recovery, state transitions), discovery manifest (filesystem-based with `tempfile`/`temp_env`), CLI signer (bins dir discovery), neural API (MCP tool mapping, capability list structure, socket path edge cases).
- **`specs/DEPENDENCY_EVOLUTION.md`**: Tracks planned migrations for `bincode v1 → v2`, `mdns → tokio-native`, and completed `sled → redb`.

### Changed
- **Deprecated API removal**: Removed `discover_from_songbird`, `advertise_to_songbird`, `heartbeat_songbird`, `advertise_loamspine` and their tests — dead code eliminated.
- **`primal_names.rs` self-knowledge only**: Removed hardcoded external primal names (`SONGBIRD`, `NESTGATE`, `BEARDOG`, `TOADSTOOL`, `CORALREEF`, `RHIZOCRYPT`, `SWEETGRASS`, `SQUIRREL`). Only `SELF_ID`, `BIOMEOS`, `BIOMEOS_SOCKET_DIR` remain — primals discover others at runtime.
- **`config.rs` songbird alias removed**: `#[serde(alias = "songbird")]` on `DiscoveryMethod::ServiceRegistry` removed.
- **tokio features narrowed**: `"full"` → `["macros", "rt", "rt-multi-thread", "net", "io-util", "sync", "time", "signal"]` — faster compile, smaller dependency footprint.
- **Smart refactor `jsonrpc/tests.rs`**: 1,136 → 610 lines + `tests_protocol.rs` (526 lines) — protocol-level tests extracted as cohesive domain module.

### Metrics
- Tests: 1,312 → **1,397** (+85)
- Coverage: 92.11% → **93.96% line** / 90.33% → **92.60% region**
- Source files: 131 → **129** (deprecated code removed, test module added)
- Clippy: 0 warnings (pedantic + nursery, all features, all targets)
- Doc warnings: 0
- All 129 files under 1,000 lines (max: 899)

## [0.9.14] - 2026-03-24

### Changed
- **`const fn` promotions**: 11 functions promoted — `UsageSummary::is_empty`, `default_contribution_weight`, `AttestationRequirement::is_required`, `RelendingChain::new`, `CircuitBreaker::new`, `RetryPolicy::new`/`max_retries_value`, `ResilientAdapter::new`, `ExpirySweeper::new`, `StreamItem::data`, `hash_u32`. Workspace lint `missing_const_for_fn` evolved from `allow` to `warn`.
- **`#[non_exhaustive]` forward compatibility**: 14 public enums protected — `LoamSpineError`, `IpcErrorPhase`, `ApiError`, `ServerError`, `CircuitState`, `SpineState`, `PrimalState`, `HealthStatus`, `ServiceState`, `CapabilityStatus`, `PropagationPolicy`, `AttestationRequirement`, `DepartureReason`, `SliceOperationType`. Cross-crate `From<LoamSpineError>` match updated with catch-all arm.
- **`DiscoveryProtocol` disambiguation**: Infant discovery `DiscoveryMethod` renamed to `DiscoveryProtocol` to resolve naming collision with `config::DiscoveryMethod` (46 references across 3 files).
- **`TarpcServerConfig` configurable**: Hardcoded `TARPC_MAX_CONCURRENT_REQUESTS` and `TARPC_MAX_CHANNELS_PER_IP` evolved to `TarpcServerConfig` struct with `run_tarpc_server_with_config()`. Backward-compatible `run_tarpc_server()` preserved.

### Refactored
- **`sled_tests.rs`**: 954 → 725 lines — certificate storage tests extracted to `sled_tests_certificate.rs` (206 lines) following `redb_tests_cert_errors.rs` domain-split pattern.

### Metrics
- Tests: 1,312 passing (unchanged)
- Coverage: 92.11% line / 90.33% region / 87.83% function
- Source files: 130 → 131 (+1 extracted test file)
- Clippy: 0 warnings (pedantic + nursery + `missing_const_for_fn` at warn level)
- Doc warnings: 0
- All 131 files under 1,000 lines (max: 885)

## [0.9.13] - 2026-03-24

### Changed
- **JSON-RPC 2.0 strict compliance**: `process_request` rewritten — validates `jsonrpc: "2.0"` field (returns `INVALID_REQUEST` -32600 on mismatch), suppresses responses for notifications (missing/null `id`), HTTP notifications return `204 No Content`.
- **Serialization safety**: All `serde_json::to_vec().unwrap_or_default()` replaced with `serialize_response()` helper — logs errors via `tracing::error!` instead of silently producing empty bytes.
- **`JsonRpcResponse::error()`**: `message: String` → `message: impl Into<String>` for ergonomic call sites.
- **`TimeMarker::branch()`/`tag()`**: `name: String, created_by: String` → `impl Into<String>` parameters.
- **`Signature` deserialization**: Custom `ByteBufferVisitor` replaces `Vec<u8>` intermediary — binary codecs (bincode/postcard) receive owned bytes directly via `visit_byte_buf`.

### Refactored
- **`spine.rs`**: 854 → 438 lines — tests extracted to `spine_tests.rs` + `spine_proptests.rs` via `#[path]`.
- **`waypoint.rs`**: 815 → 511 lines — tests extracted to `waypoint_tests.rs` via `#[path]`.

### Metrics
- Tests: 1,312 passing
- Source files: 127 → 130 (+3 extracted test files)
- Clippy: 0 warnings (pedantic + nursery, all features, all targets)
- Doc warnings: 0
- All 130 files under 1,000 lines (max: 954)

## [0.9.12] - 2026-03-24

### Changed
- **`#![forbid(unsafe_code)]`**: Evolved from `deny` to `forbid` in workspace-level lints and `loam-spine-core` crate attribute. Zero unsafe code in entire codebase, including tests.
- **Spec smart-refactor**: `LOAMSPINE_SPECIFICATION.md` reduced from 1,521 to 1,089 lines by deduplicating data model definitions (cross-references `DATA_MODEL.md`) and certificate appendix (cross-references `CERTIFICATE_LAYER.md`).

### Added
- **29 new tests**: Redb (corrupt entry via index, short index key), sled (corrupt bincode in get_spine/get_entry/get_certificate, cross-spine iteration stop), SQLite (`temporary()` constructors for all 4 storage types, `flush()` for 3 types, get_entry_nonexistent), types (`Did::from(String)`, `Signature::default`, `Timestamp::Display`, `ByteBuffer from &str`), trio_types (`default_contribution_weight`, `as_str` accessors), waypoint (`RelendingChain::new`, `DepartureReason::Relend` display, `SliceOperationType::name` variants), streaming (empty line skipping), transport (`from_bytes` zero-copy, `SuccessTransport::new`).
- **`LICENSE-ORC`**: ORC license file for game mechanics (scyBorg triple license).
- **`LICENSE-CC-BY-SA`**: CC-BY-SA-4.0 license file for creative content and documentation.

### Fixed
- **Clippy all-targets**: 8 errors in `sqlite/tests.rs` resolved — 2 unused variables renamed with underscore prefix, 6 redundant closures replaced with `PoisonError::into_inner` method reference.

### Metrics
- Tests: 1,312 passing (up from 1,283)
- Coverage: 90.02% line / 91.99% region / 86.30% function
- Clippy: 0 warnings (pedantic + nursery, all features, all targets)
- Unsafe: 0 (`#![forbid(unsafe_code)]`, was `#![deny(unsafe_code)]`)
- Max file: 954 lines (all 124 files under 1,000)
- License: AGPL-3.0-or-later + ORC + CC-BY-SA-4.0 (scyBorg triple)

## [0.9.11] - 2026-03-23

### Added
- **`ResilientAdapter::execute_classified`**: Accepts `is_transient` closure for selective retries — permanent errors fail fast, transient errors trigger exponential backoff.
- **MCP tool completeness test**: Enforces parity between `capability_list()` methods and MCP tool schemas/`mcp_tool_to_rpc` mappings. 7 missing methods added (`spine.seal`, `entry.get_tip`, `certificate.verify`, `slice.anchor`, `session.commit`, etc.).
- **`NDJSON_PROTOCOL_VERSION`**: Protocol version constant for NDJSON streaming.
- **`read_ndjson_stream`**: Async helper parsing `StreamItem`s from any `AsyncBufRead` — handles blank lines, parse errors, and terminal items.
- **27 new tests**: ResilientSyncEngine (6), SQLite corrupt data (8), sync wire edge cases (3), NDJSON streaming (3), MCP completeness (3), resilience classification (2), ChainError option (2).
- **CC-BY-SA-4.0 headers**: All 15 `specs/` + 6 root markdown files now have scyBorg documentation license SPDX headers.

### Changed
- **`ChainError::HashMismatch`**: `expected`/`actual` fields evolved from `[0u8; 32]` sentinel to `Option<EntryHash>`.
- **`hickory-resolver` feature-gated**: New `dns-srv` feature (default-on). Builds clean with `--no-default-features --features redb-storage`.
- **`mcp_tool_to_rpc` naming**: `capability_list` now correctly maps to `capability.list` (was `capabilities.list`).
- **`deregister_from_neural_api`**: Uses `extract_rpc_error` for structured JSON-RPC error handling.
- **`mcp_tools_list`**: `#[expect(clippy::too_many_lines)]` for declarative schema (justified).

### Fixed
- **SPDX license mismatch**: STATUS.md, WHATS_NEXT.md, KNOWN_ISSUES.md corrected from AGPL-3.0 to CC-BY-SA-4.0 (documentation, not code).

## [0.9.10] - 2026-03-23

### Fixed
- **3 doc warnings**: Unresolved intra-doc links to `ResilientAdapter`, `CircuitBreaker`, `RetryPolicy` in `sync/mod.rs` and `discovery_client/mod.rs` resolved with fully-qualified `crate::` paths.
- **STATUS.md accuracy**: `#[allow]` metric corrected to reflect 2 justified production exceptions (tarpc wildcard imports).
- **Hardcoded `/tmp/` paths**: 6 test paths in `lib.rs` evolved to `tempfile::tempdir()` for CI safety and parallel test isolation.

### Changed
- **`#[allow]` → `#[expect(reason)]` in tests**: 20 test/bench/example files migrated. Unfulfilled expectations removed (lints that don't fire in test/bench/example targets need no suppression).
- **Root docs updated**: README.md, CONTRIBUTING.md, CHANGELOG.md, STATUS.md accuracy aligned with actual state.

### Metrics
- Tests: 1,256 passing (unchanged)
- Coverage: 92%+ line / 90%+ region / 86%+ function (unchanged)
- Clippy: 0 warnings (pedantic + nursery, all features, all targets)
- Doc warnings: 0 (was 3)
- Unsafe: 0 in production and tests
- Max file: 865 lines (all under 1,000)
- cargo deny: all four checks pass

## [0.9.9] - 2026-03-23

### Added
- **`ResilientSyncEngine`**: Circuit-breaker + retry wrapper for `SyncEngine` outbound federation IPC. Uses lock-free atomic `CircuitBreaker` and exponential backoff `RetryPolicy`.
- **MCP `tools.list` / `tools.call`**: Model Context Protocol support — AI agents discover and invoke LoamSpine operations via structured tool schemas. 11 tools with `inputSchema` definitions.
- **10 new certificate proptests**: Creation invariants, loan holder semantics, serde roundtrip, state transitions, loan terms builder preservation.
- **Niche self-knowledge expanded**: `tools.list` and `tools.call` in METHODS, SEMANTIC_MAPPINGS, and COST_ESTIMATES.

### Changed
- **JSON-RPC dispatcher**: Refactored to `dispatch` / `dispatch_inner` split to support recursive `tools.call` → RPC dispatch without infinite async future sizes.
- **Zero debt audit**: Confirmed zero TODOs, zero FIXMEs, zero production mocks, zero hardcoded addresses, all files under 1000 lines.

### Metrics
- Tests: 1,256 passing (up from 1,247)
- Coverage: 92%+ line / 90%+ region / 86%+ function (unchanged)
- Clippy: 0 warnings (pedantic + nursery, all features)
- Doc warnings: 0
- Unsafe: 0 in production and tests
- Max file: 865 lines (all under 1,000)
- cargo deny: all four checks pass

## [0.9.8] - 2026-03-23

### Added
- **`normalize_method()`**: Absorbed from barraCuda v0.3.7.
- **`extract_rpc_result` + `extract_rpc_result_typed`**: Utilities for extracting and typing JSON-RPC results.
- **9 new proptests** for Entry and Spine invariants.

### Changed
- **`IpcPhase` → `IpcErrorPhase`**: Renamed with backward-compatible alias for existing call sites.
- **`SyncEngine`**: Evolved from flat `Network` errors to structured `IpcErrorPhase`.
- **Cast lints at workspace level**: `cast_possible_truncation`, `cast_sign_loss`, `cast_precision_loss`, `cast_possible_wrap` set to deny — zero violations.
- **Ecosystem patterns**: Absorbed from 9 springs + 10 primals review.
- **wateringHole**: `PRIMAL_REGISTRY.md` and `LOAMSPINE_LEVERAGE_GUIDE.md` updated.
- **provenance-trio-types**: Blocker documented as resolved.

### Metrics
- Tests: 1,247 passing
- Coverage: 92%+ line / 90%+ region / 86%+ function (unchanged from v0.9.7)
- Clippy: 0 warnings (pedantic + nursery, all features)
- Doc warnings: 0
- Unsafe: 0 in production and tests
- Max file: 865 lines (all 124 files under 1,000)
- Source files: 124 `.rs` files (unchanged)
- cargo deny: all four checks pass

## [0.9.7] - 2026-03-23

### Changed
- **tarpc feature trimming**: `features = ["full"]` replaced with explicit list; drops `serde-transport-bincode` to eliminate bincode v1 via tokio-serde transitive path.
- **`deny.toml` accuracy**: Advisory comments corrected — fxhash/instant traced to sled (not tarpc); bincode v1 to direct dep; opentelemetry_sdk to tarpc hard dep. Three mdns-related advisories documented (async-std, net2, proc-macro-error).
- **`cargo deny check` now passes clean**: advisories ok, bans ok, licenses ok, sources ok. Added `allow-wildcard-paths`, `publish = false` on all workspace crates, `wrappers = ["rusqlite"]` for libsqlite3-sys.
- **Sync streaming coverage**: 7 new tests for `push_entries_streaming` and `pull_entries_streaming`. Sync module line coverage: 69% → 91%.
- **`#[allow(deprecated)]` → `#[expect(deprecated, reason)]`**: Remaining two test-only deprecated aliases migrated.
- **Hardcoding eliminated**: Port 443 → `HTTPS_DEFAULT_PORT`; capability strings → `external::*` in infant discovery DNS SRV mapping.
- **unsafe eliminated**: All `infant_discovery` test env mutations migrated to `temp_env::with_vars` + phased `block_on`.
- **Smart refactors**: `redb_tests.rs` split by domain (574 + 395); `jsonrpc/tests.rs` split by domain (588 + 379).

### Removed
- Empty `examples/` directory.

### Metrics
- Tests: 1,232 passing
- Coverage: 92.23% line / 90.46% region / 86.52% function
- Clippy: 0 warnings (pedantic + nursery, all features)
- Doc warnings: 0
- Unsafe: 0 in production and tests
- Max file: 865 lines (all 124 files under 1,000)
- cargo deny: all four checks pass

## [0.9.6] - 2026-03-17

### Added
- **`CONTEXT.md`**: AI-discoverable context block per PUBLIC_SURFACE_STANDARD (65 lines). Describes LoamSpine's role, capabilities, and boundaries for cold-reader AI/human consumption.
- **"Part of ecoPrimals" footer**: Added to README.md per PUBLIC_SURFACE_STANDARD Layer 2.
- **`capabilities.list` canonical method**: JSON-RPC dispatcher now responds to `capabilities.list` (Semantic Method Naming Standard v2.1), `capability.list` (legacy), and `primal.capabilities` (alias).

### Changed
- **`health.liveness` response standardized**: Returns `{"status": "alive"}` per Semantic Method Naming Standard v2.1 (was `{"alive": true}` with boolean field).
- **`#[allow]` → `#[expect(reason)]` bulk migration**: 30+ test files migrated from silent `#[allow(clippy::...)]` to enforced `#[expect(clippy::..., reason = "...")]`. Dead attributes removed where lints didn't fire (signals, spine, slice, discovery_client). `redundant_clone` attributes removed where clippy no longer triggers.
- **Smart refactor `neural_api.rs`**: 871 lines → `neural_api.rs` (384) + `neural_api_tests.rs` (489). Same `#[path]` pattern as lifecycle.rs and certificate.rs.

### Metrics
- Tests: 1,226 passing
- Clippy: 0 warnings (pedantic + nursery, all features)
- Doc warnings: 0
- Unsafe in production: 0
- Max file size: 489 lines (all 126 files under 1,000)
- Source files: 126 `.rs` files (up from 125)
- License: AGPL-3.0-or-later

## [0.9.5] - 2026-03-17

### Added
- **`dispatch_typed` method**: JSON-RPC server now classifies dispatch results into `DispatchOutcome` — `ProtocolError` (parse, method-not-found, invalid params) vs `ApplicationError` (domain errors). Ecosystem consistency with rhizoCrypt/airSpring dispatch patterns.
- **`outcome_to_response` helper**: Maps `DispatchOutcome` variants back to JSON-RPC wire format with appropriate error codes.
- **Streaming sync methods**: `push_entries_streaming` and `pull_entries_streaming` in `SyncProtocol` emit `StreamItem` variants (Data/Progress/End/Error) via `tokio::sync::mpsc::Sender` for pipeline coordination.
- **4 sled storage error-path tests**: `sled_list_spines_with_malformed_keys_skips_invalid`, `sled_list_certificates_with_malformed_keys_skips_invalid`, `sled_entry_index_missing_entry_skipped`, `sled_get_entries_for_spine_corrupted_entry_in_index`.

### Changed
- **`OrExit` tracing evolution**: `eprintln!` calls in `OrExit` trait implementations replaced with `tracing::error!` for structured logging consistency. Error context preserved in tracing span.
- **Zero-copy `pull_from_peer`**: `entries_json.clone()` eliminated — uses `serde_json::Value::remove()` for ownership transfer from parsed JSON response.
- **Zero-copy `push_entries`**: Clone eliminated via try-then-own pattern — attempts network push with reference, only takes ownership of entries vector for pending queue on failure.
- **Smart refactor `lifecycle.rs`**: 888 lines → `lifecycle.rs` (442) + `lifecycle_tests.rs` (444). Test extraction uses `#[path = "lifecycle_tests.rs"]` pattern consistent with `certificate.rs`.
- **`#[expect]` lint refinement**: Removed unfulfilled `clippy::expect_used` and `clippy::panic` expectations from `jsonrpc/mod.rs`, `sync/mod.rs`, and `certificate.rs` test modules. Only genuinely triggered lints retained.
- **Doc link evolution**: `StreamItem` variant references in sync module doc comments use fully qualified paths (`crate::streaming::StreamItem::Progress`) for Rustdoc resolution.

### Metrics
- Tests: 1,226 passing (up from 1,221)
- Coverage: TBD (v0.9.5 additions target storage error paths)
- Clippy: 0 warnings (pedantic + nursery, all features)
- Doc warnings: 0
- Unsafe in production: 0
- Max file size: 955 lines (all 125 files under 1,000)
- Source files: 125 `.rs` files (up from 123)
- License: AGPL-3.0-or-later

