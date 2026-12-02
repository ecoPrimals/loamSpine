# CERTIFICATE LAYER — page 2 of 2

## 5. Certificate History

### 5.1 History Retrieval

```rust
/// Get full certificate history
pub async fn get_certificate_history(
    cert_id: CertificateId,
    cert_store: &impl CertificateStore,
    spine_store: &impl SpineStore,
) -> Result<CertificateHistory, LoamError> {
    let cert = cert_store.get(cert_id).await?
        .ok_or(LoamError::CertificateNotFound(cert_id))?;
    
    let mut ownership_records = Vec::new();
    let mut loan_records = Vec::new();
    let mut operation_records = Vec::new();
    
    // Start from mint entry
    let mint_entry = spine_store
        .get_by_hash(&cert.mint_info.entry)
        .await?
        .ok_or(LoamError::EntryNotFound(cert.mint_info.entry))?;
    
    ownership_records.push(OwnershipRecord {
        owner: cert.mint_info.minter.clone(),
        entry: cert.mint_info.entry,
        spine: cert.mint_info.spine,
        from: cert.mint_info.timestamp,
        until: None,
        acquisition: AcquisitionType::Mint,
    });
    
    // Traverse all certificate entries
    let entries = spine_store
        .get_entries_by_certificate(cert_id)
        .await?;
    
    let mut current_owner = cert.mint_info.minter.clone();
    let mut current_from = cert.mint_info.timestamp;
    
    for entry in entries {
        match &entry.entry_type {
            EntryType::CertificateTransfer { from, to, .. } => {
                // Close previous ownership
                if let Some(last) = ownership_records.last_mut() {
                    last.until = Some(entry.timestamp);
                }
                
                ownership_records.push(OwnershipRecord {
                    owner: to.clone(),
                    entry: entry.compute_hash(),
                    spine: cert.current_location.spine,
                    from: entry.timestamp,
                    until: None,
                    acquisition: AcquisitionType::Transfer { from: from.clone() },
                });
                
                current_owner = to.clone();
                current_from = entry.timestamp;
            }
            
            EntryType::CertificateLoan { lender, borrower, terms, .. } => {
                loan_records.push(LoanRecord {
                    loan_entry: entry.compute_hash(),
                    lender: lender.clone(),
                    borrower: borrower.clone(),
                    terms: terms.clone(),
                    started_at: entry.timestamp,
                    ended_at: None,
                    return_entry: None,
                    usage_summary: None,
                });
            }
            
            EntryType::CertificateReturn { loan_entry, usage_summary, .. } => {
                // Find and update matching loan
                if let Some(loan) = loan_records.iter_mut().find(|l| l.loan_entry == *loan_entry) {
                    loan.ended_at = Some(entry.timestamp);
                    loan.return_entry = Some(entry.compute_hash());
                    loan.usage_summary = usage_summary.clone();
                }
            }
            
            _ => {}
        }
    }
    
    Ok(CertificateHistory {
        certificate: cert,
        ownership_records,
        loan_records,
        operation_records,
    })
}
```

### 5.2 Provenance Proof

```rust
/// Generate provenance proof for a certificate
pub async fn generate_provenance_proof(
    cert_id: CertificateId,
    cert_store: &impl CertificateStore,
    spine_store: &impl SpineStore,
) -> Result<ProvenanceProof, LoamError> {
    let history = get_certificate_history(cert_id, cert_store, spine_store).await?;
    
    // Generate inclusion proofs for key entries
    let mut entry_proofs = Vec::new();
    
    // Mint entry proof
    let mint_proof = InclusionProof::generate(
        &spine_store.get_spine(history.certificate.mint_info.spine).await?.unwrap(),
        history.certificate.mint_info.entry,
        spine_store,
    ).await?;
    entry_proofs.push(mint_proof);
    
    // Transfer entry proofs
    for record in &history.ownership_records {
        if !matches!(record.acquisition, AcquisitionType::Mint) {
            let spine = spine_store.get_spine(record.spine).await?.unwrap();
            let proof = InclusionProof::generate(&spine, record.entry, spine_store).await?;
            entry_proofs.push(proof);
        }
    }
    
    // Current state proof
    let current_proof = InclusionProof::generate(
        &spine_store.get_spine(history.certificate.current_location.spine).await?.unwrap(),
        history.certificate.current_location.entry,
        spine_store,
    ).await?;
    
    Ok(ProvenanceProof {
        cert_id,
        current_owner: history.certificate.owner.clone(),
        mint_proof: entry_proofs.first().cloned().unwrap(),
        transfer_proofs: entry_proofs[1..].to_vec(),
        current_proof,
        history_summary: HistorySummary {
            transfer_count: history.ownership_records.len() as u64 - 1,
            loan_count: history.loan_records.len() as u64,
            age_nanos: current_timestamp_nanos() - history.certificate.created_at,
        },
        timestamp: current_timestamp_nanos(),
    })
}

/// Provenance proof
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ProvenanceProof {
    pub cert_id: CertificateId,
    pub current_owner: Did,
    pub mint_proof: InclusionProof,
    pub transfer_proofs: Vec<InclusionProof>,
    pub current_proof: InclusionProof,
    pub history_summary: HistorySummary,
    pub timestamp: u64,
}

/// History summary
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct HistorySummary {
    pub transfer_count: u64,
    pub loan_count: u64,
    pub age_nanos: u64,
}
```

---

## 6. Certificate Verification

```rust
/// Verify certificate authenticity and ownership
pub async fn verify_certificate(
    cert_id: CertificateId,
    expected_owner: Option<&Did>,
    cert_store: &impl CertificateStore,
    spine_store: &impl SpineStore,
    beardog: &impl BearDogClient,
) -> Result<VerificationResult, LoamError> {
    // 1. Get certificate
    let cert = cert_store.get(cert_id).await?
        .ok_or(LoamError::CertificateNotFound(cert_id))?;
    
    // 2. Verify chain integrity
    let chain_valid = verify_certificate_chain(cert_id, spine_store, beardog).await?;
    
    // 3. Verify current owner
    let owner_valid = expected_owner
        .map(|expected| &cert.owner == expected)
        .unwrap_or(true);
    
    // 4. Verify mint entry
    let mint_entry = spine_store.get_by_hash(&cert.mint_info.entry).await?
        .ok_or(LoamError::EntryNotFound(cert.mint_info.entry))?;
    
    let mint_valid = mint_entry.verify_signature(beardog).await?;
    
    // 5. Verify current state entry
    let current_entry = spine_store.get_by_hash(&cert.current_location.entry).await?
        .ok_or(LoamError::EntryNotFound(cert.current_location.entry))?;
    
    let current_valid = current_entry.verify_signature(beardog).await?;
    
    // 6. Build result
    let all_valid = chain_valid && owner_valid && mint_valid && current_valid;
    
    Ok(VerificationResult {
        cert_id,
        valid: all_valid,
        owner: cert.owner.clone(),
        state: cert.state.clone(),
        checks: VerificationChecks {
            chain_valid,
            owner_valid,
            mint_valid,
            current_valid,
        },
        timestamp: current_timestamp_nanos(),
    })
}

/// Verification result
#[derive(Clone, Debug)]
pub struct VerificationResult {
    pub cert_id: CertificateId,
    pub valid: bool,
    pub owner: Did,
    pub state: CertificateState,
    pub checks: VerificationChecks,
    pub timestamp: u64,
}

/// Individual verification checks
#[derive(Clone, Debug)]
pub struct VerificationChecks {
    pub chain_valid: bool,
    pub owner_valid: bool,
    pub mint_valid: bool,
    pub current_valid: bool,
}
```

---

## 7. References

- [LOAMSPINE_SPECIFICATION.md](./LOAMSPINE_SPECIFICATION.md) — Full specification
- [DATA_MODEL.md](./DATA_MODEL.md) — Data structures
- [WAYPOINT_SEMANTICS.md](./WAYPOINT_SEMANTICS.md) — Loan mechanics
- [API_SPECIFICATION.md](./API_SPECIFICATION.md) — API definitions

---

*LoamSpine: The permanent record that gives memory its meaning.*

