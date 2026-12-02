# LOAMSPINE SPECIFICATION — page 2 of 2

## 8. API Specification

### 8.1 Pure Rust RPC Philosophy

LoamSpine uses **pure Rust RPC**—no gRPC, no protobuf, no C++ tooling.

| ❌ What We Don't Use | ✅ What We Use |
|---------------------|----------------|
| gRPC | tarpc (pure Rust) |
| protobuf/proto files | serde (native Rust) |
| protoc (C++ compiler) | cargo build only |
| tonic | pure Rust JSON-RPC 2.0 |

This aligns with the **Primal Sovereignty** principle: no external tooling, no vendor lock-in, no C++ dependencies.

See [PURE_RUST_RPC.md](./PURE_RUST_RPC.md) for the full philosophy.

### 8.2 tarpc Service Trait

```rust
#[tarpc::service]
pub trait LoamSpineRpc {
    // Spine management
    async fn create_spine(request: CreateSpineRequest) -> Result<CreateSpineResponse, ApiError>;
    async fn get_spine(request: GetSpineRequest) -> Result<GetSpineResponse, ApiError>;
    async fn seal_spine(request: SealSpineRequest) -> Result<SealSpineResponse, ApiError>;
    
    // Entry operations
    async fn append_entry(request: AppendEntryRequest) -> Result<AppendEntryResponse, ApiError>;
    async fn get_entry(request: GetEntryRequest) -> Result<GetEntryResponse, ApiError>;
    async fn get_tip(request: GetTipRequest) -> Result<GetTipResponse, ApiError>;
    
    // Certificate operations
    async fn mint_certificate(request: MintCertificateRequest) -> Result<MintCertificateResponse, ApiError>;
    async fn transfer_certificate(request: TransferCertificateRequest) -> Result<TransferCertificateResponse, ApiError>;
    async fn loan_certificate(request: LoanCertificateRequest) -> Result<LoanCertificateResponse, ApiError>;
    async fn return_certificate(request: ReturnCertificateRequest) -> Result<ReturnCertificateResponse, ApiError>;
    async fn get_certificate(request: GetCertificateRequest) -> Result<GetCertificateResponse, ApiError>;
    
    // Waypoint operations
    async fn anchor_slice(request: AnchorSliceRequest) -> Result<AnchorSliceResponse, ApiError>;
    async fn checkout_slice(request: CheckoutSliceRequest) -> Result<CheckoutSliceResponse, ApiError>;
    
    // Integration
    async fn commit_session(request: CommitSessionRequest) -> Result<CommitSessionResponse, ApiError>;
    async fn commit_braid(request: CommitBraidRequest) -> Result<CommitBraidResponse, ApiError>;
    
    // Health
    async fn health_check(request: HealthCheckRequest) -> Result<HealthCheckResponse, ApiError>;
}
```

### 8.3 JSON-RPC 2.0 Endpoint

External clients use JSON-RPC 2.0 for universal access:

```bash
# Health check
curl -X POST http://localhost:8080/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "method": "loamspine.healthCheck", "params": {}, "id": 1}'

# Create spine
curl -X POST http://localhost:8080/rpc \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "method": "loamspine.createSpine", "params": {"name": "my-spine", "owner": {"value": "did:key:z6Mk..."}}, "id": 2}'
```

See [API_SPECIFICATION.md](./API_SPECIFICATION.md) for the full API reference.

---

## 9. Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Entry append latency | < 10ms | p99, with signature |
| Entry read latency | < 1ms | By hash |
| Chain verification | < 1s | 100k entries |
| Inclusion proof generation | < 10ms | Single entry |
| Certificate lookup | < 5ms | By ID |
| Sync throughput | > 1000 entries/sec | Between peers |
| Storage efficiency | < 1KB | Per entry (excluding payload) |

---

## 10. Security Considerations

### 10.1 Immutability Guarantees

- Entries cannot be modified after commit
- Hash chain ensures tamper detection
- Signatures provide non-repudiation
- Replication prevents single-point deletion

### 10.2 Access Control

- Spine owners control append access
- Read access configurable per spine
- Certificates have ownership-based access
- BearDog policies enforce all access

### 10.3 Privacy

- Spine contents can be encrypted
- Certificate metadata supports selective disclosure
- Proofs reveal minimal information
- Zero-knowledge proofs for sensitive claims (future)

### 10.4 Availability

- Replication ensures durability
- Federation prevents central control
- Archive policy preserves historical data
- Cold storage for long-term retention

---

## 11. Implementation Roadmap

### Phase 1: Core Engine (4 weeks)
- [ ] Entry and Spine data structures
- [ ] Append-only entry store (SQLite)
- [ ] Basic chain verification
- [ ] BearDog signing integration

### Phase 2: Certificates (3 weeks)
- [ ] Certificate mint/transfer/loan
- [ ] Certificate history tracking
- [ ] Ownership verification

### Phase 3: Proofs (2 weeks)
- [ ] Inclusion proof generation
- [ ] Certificate proof generation
- [ ] Proof verification

### Phase 4: Replication (3 weeks)
- [ ] Sync protocol implementation
- [ ] Peer discovery (via Songbird)
- [ ] Conflict detection

### Phase 5: Integration (2 weeks)
- [ ] RhizoCrypt session commits
- [ ] SweetGrass Braid commits
- [ ] Songbird UPA registration

### Phase 6: Performance & Hardening (2 weeks)
- [ ] Benchmarking and optimization
- [ ] PostgreSQL backend
- [ ] Security audit

---

## 12. References

### ecoPrimals Specifications
- [PURE_RUST_RPC.md](./PURE_RUST_RPC.md) — Pure Rust RPC philosophy (no gRPC)
- [API_SPECIFICATION.md](./API_SPECIFICATION.md) — tarpc + JSON-RPC 2.0 API
- [RhizoCrypt Specification](../../rhizoCrypt/specs/) — Ephemeral DAG
- [SweetGrass Specification](../../sweetGrass/specs/) — Semantic attribution
- [BearDog Specification](../../bearDog/specs/) — Identity and signing

### External Resources
- [Merkle Trees](https://en.wikipedia.org/wiki/Merkle_tree) — Cryptographic verification
- [Certificate Transparency](https://certificate.transparency.dev/) — Append-only log inspiration
- [Git Object Model](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) — Content-addressed storage
- [tarpc Documentation](https://docs.rs/tarpc/) — Pure Rust RPC framework
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification) — Hand-rolled pure Rust implementation (no jsonrpsee dependency)

---

## Appendix A: Certificate Lifecycle Example

For a complete game-key lifecycle walkthrough (mint, sell, loan, play, return, verify),
see [CERTIFICATE_LAYER.md](CERTIFICATE_LAYER.md).

---

*LoamSpine: The permanent record that gives memory its meaning.*

