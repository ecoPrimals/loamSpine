# DATA MODEL — page 2 of 2

}

/// Full certificate history
#[derive(Clone, Debug)]
pub struct CertificateHistory {
    pub certificate: Certificate,
    pub ownership_records: Vec<OwnershipRecord>,
    pub loan_records: Vec<LoanRecord>,
    pub operation_records: Vec<OperationRecord>,
}

/// Loan record
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct LoanRecord {
    pub loan_entry: EntryHash,
    pub lender: Did,
    pub borrower: Did,
    pub terms: LoanTerms,
    pub started_at: u64,
    pub ended_at: Option<u64>,
    pub return_entry: Option<EntryHash>,
    pub usage_summary: Option<UsageSummary>,
}
```

---

## 6. Chain Structure

### 6.1 Chain Index

```rust
/// Chain index for efficient traversal
#[derive(Clone, Debug, Default)]
pub struct ChainIndex {
    /// Entry hash → Entry index
    hash_to_index: HashMap<EntryHash, u64>,
    
    /// Entry index → Entry hash
    index_to_hash: BTreeMap<u64, EntryHash>,
    
    /// Entry hash → Next entry hash (forward links)
    next: HashMap<EntryHash, EntryHash>,
    
    /// Entries by type
    by_type: HashMap<String, Vec<EntryHash>>,
    
    /// Entries by committer
    by_committer: HashMap<Did, Vec<EntryHash>>,
    
    /// Certificate entries
    by_certificate: HashMap<CertificateId, Vec<EntryHash>>,
    
    /// Slice entries
    by_slice: HashMap<SliceId, Vec<EntryHash>>,
}

impl ChainIndex {
    /// Index an entry
    pub fn index_entry(&mut self, entry: &Entry) {
        let hash = entry.compute_hash();
        
        // Index by hash and position
        self.hash_to_index.insert(hash, entry.index);
        self.index_to_hash.insert(entry.index, hash);
        
        // Link from previous
        if let Some(prev) = entry.previous {
            self.next.insert(prev, hash);
        }
        
        // Index by type
        let type_key = entry.entry_type.domain().to_string();
        self.by_type.entry(type_key).or_default().push(hash);
        
        // Index by committer
        self.by_committer
            .entry(entry.committer.clone())
            .or_default()
            .push(hash);
        
        // Index by certificate if applicable
        if let Some(cert_id) = extract_certificate_id(&entry.entry_type) {
            self.by_certificate.entry(cert_id).or_default().push(hash);
        }
        
        // Index by slice if applicable
        if let Some(slice_id) = extract_slice_id(&entry.entry_type) {
            self.by_slice.entry(slice_id).or_default().push(hash);
        }
    }
    
    /// Get entry by index
    pub fn get_by_index(&self, index: u64) -> Option<EntryHash> {
        self.index_to_hash.get(&index).copied()
    }
    
    /// Get index by hash
    pub fn get_index(&self, hash: &EntryHash) -> Option<u64> {
        self.hash_to_index.get(hash).copied()
    }
    
    /// Get next entry
    pub fn get_next(&self, hash: &EntryHash) -> Option<EntryHash> {
        self.next.get(hash).copied()
    }
    
    /// Get entries in range
    pub fn get_range(&self, start: u64, end: u64) -> Vec<EntryHash> {
        self.index_to_hash
            .range(start..end)
            .map(|(_, hash)| *hash)
            .collect()
    }
}
```

### 6.2 Chain Verification

```rust
/// Chain verification result
#[derive(Clone, Debug)]
pub struct ChainVerification {
    pub spine_id: SpineId,
    pub entries_verified: u64,
    pub valid: bool,
    pub errors: Vec<ChainError>,
}

/// Chain error
#[derive(Clone, Debug)]
pub enum ChainError {
    /// Previous hash mismatch
    HashMismatch {
        index: u64,
        expected: EntryHash,
        actual: EntryHash,
    },
    
    /// Invalid signature
    InvalidSignature {
        index: u64,
        committer: Did,
    },
    
    /// Missing required attestation
    MissingAttestation {
        index: u64,
        required: AttestationType,
    },
    
    /// Invalid entry type for spine
    InvalidEntryType {
        index: u64,
        entry_type: String,
    },
    
    /// Timestamp regression
    TimestampRegression {
        index: u64,
        previous: u64,
        current: u64,
    },
    
    /// Gap in index
    IndexGap {
        expected: u64,
        actual: u64,
    },
}

/// Verify chain integrity
pub async fn verify_chain(
    spine: &Spine,
    store: &impl EntryStore,
    beardog: &impl BearDogClient,
) -> Result<ChainVerification, LoamError> {
    let mut errors = Vec::new();
    let mut prev_entry: Option<Entry> = None;
    
    // Iterate through all entries
    let entries = store.iter_spine(spine.id);
    pin_mut!(entries);
    
    while let Some(entry_result) = entries.next().await {
        let entry = entry_result?;
        
        // Verify index continuity
        if let Some(prev) = &prev_entry {
            if entry.index != prev.index + 1 {
                errors.push(ChainError::IndexGap {
                    expected: prev.index + 1,
                    actual: entry.index,
                });
            }
            
            // Verify hash link
            let prev_hash = prev.compute_hash();
            if entry.previous != Some(prev_hash) {
                errors.push(ChainError::HashMismatch {
                    index: entry.index,
                    expected: prev_hash,
                    actual: entry.previous.unwrap_or([0u8; 32]),
                });
            }
            
            // Verify timestamp progression
            if entry.timestamp < prev.timestamp {
                errors.push(ChainError::TimestampRegression {
                    index: entry.index,
                    previous: prev.timestamp,
                    current: entry.timestamp,
                });
            }
        }
        
        // Verify signature
        if !entry.verify_signature(beardog).await.unwrap_or(false) {
            errors.push(ChainError::InvalidSignature {
                index: entry.index,
                committer: entry.committer.clone(),
            });
        }
        
        prev_entry = Some(entry);
    }
    
    let entries_verified = prev_entry.map(|e| e.index + 1).unwrap_or(0);
    
    Ok(ChainVerification {
        spine_id: spine.id,
        entries_verified,
        valid: errors.is_empty(),
        errors,
    })
}
```

---

## 7. Proof Structures

### 7.1 Inclusion Proof

```rust
/// Proof that an entry exists in a spine
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct InclusionProof {
    /// The entry being proven
    pub entry: Entry,
    
    /// Entry hash
    pub entry_hash: EntryHash,
    
    /// Path from entry to tip (chain of hashes)
    pub path: Vec<EntryHash>,
    
    /// Current tip
    pub tip: EntryHash,
    
    /// Spine ID
    pub spine_id: SpineId,
    
    /// Proof timestamp
    pub timestamp: u64,
    
    /// Optional: signature from spine owner
    pub owner_attestation: Option<Signature>,
}

impl InclusionProof {
    /// Verify this proof
    pub fn verify(&self) -> bool {
        // Verify entry hash matches
        if self.entry.compute_hash() != self.entry_hash {
            return false;
        }
        
        // Verify chain links from entry to tip
        let mut current = self.entry_hash;
        
        for (i, next_hash) in self.path.iter().enumerate() {
            // In a valid chain, each entry links to the previous
            // We're going forward, so next_hash should have `previous = current`
            // For now, just verify we reach the tip
            current = *next_hash;
        }
        
        current == self.tip
    }
    
    /// Generate an inclusion proof
    pub async fn generate(
        spine: &Spine,
        entry_hash: EntryHash,
        store: &impl EntryStore,
    ) -> Result<Self, LoamError> {
        let entry = store.get_by_hash(&entry_hash).await?
            .ok_or(LoamError::EntryNotFound(entry_hash))?;
        
        // Build path from entry to tip
        let mut path = Vec::new();
        let mut current = entry_hash;
        
        while current != spine.tip {
            let next = store.get_next(&current).await?
                .ok_or(LoamError::Internal("Broken chain".into()))?;
            path.push(next);
            current = next;
        }
        
        Ok(Self {
            entry,
            entry_hash,
            path,
            tip: spine.tip,
            spine_id: spine.id,
            timestamp: current_timestamp_nanos(),
            owner_attestation: None,
        })
    }
}
```

### 7.2 Certificate Proof

```rust
/// Proof of certificate ownership and history
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct CertificateProof {
    /// Certificate ID
    pub cert_id: CertificateId,
    
    /// Current owner
    pub owner: Did,
    
    /// Mint entry with inclusion proof
    pub mint_proof: InclusionProof,
    
    /// Transfer chain (if any)
    pub transfer_proofs: Vec<InclusionProof>,
    
    /// Current state entry
    pub current_proof: InclusionProof,
    
    /// Proof timestamp
    pub timestamp: u64,
}

impl CertificateProof {
    /// Verify this proof
    pub fn verify(&self) -> bool {
        // Verify mint proof
        if !self.mint_proof.verify() {
            return false;
        }
        
        // Verify all transfer proofs
        for proof in &self.transfer_proofs {
            if !proof.verify() {
                return false;
            }
        }
        
        // Verify current proof
        if !self.current_proof.verify() {
            return false;
        }
        
        // Verify transfer chain integrity
        // (Each transfer should reference the previous owner)
        // ... additional verification logic
        
        true
    }
}
```

---

## 8. Type Aliases and Utilities

```rust
/// BearDog DID
pub type Did = String;

/// BearDog signature
pub type Signature = Vec<u8>;

/// RhizoCrypt session ID
pub type SessionId = uuid::Uuid;

/// RhizoCrypt slice ID
pub type SliceId = uuid::Uuid;

/// SweetGrass braid ID
pub type BraidId = uuid::Uuid;

/// Peer ID for replication
pub type PeerId = String;

/// Generic value type
#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(untagged)]
pub enum Value {
    Null,
    Bool(bool),
    Int(i64),
    Float(f64),
    String(String),
    Bytes(Vec<u8>),
    Array(Vec<Value>),
    Object(HashMap<String, Value>),
}

/// Payload reference
#[derive(Clone, Debug, Serialize, Deserialize, PartialEq, Eq, Hash)]
pub struct PayloadRef {
    pub hash: ContentHash,
    pub size: u64,
    pub mime_type: Option<String>,
}

/// Get current timestamp in nanoseconds
pub fn current_timestamp_nanos() -> u64 {
    std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .expect("Time went backwards")
        .as_nanos() as u64
}
```

---

## 9. References

- [ARCHITECTURE.md](./ARCHITECTURE.md) — System architecture
- [WAYPOINT_SEMANTICS.md](./WAYPOINT_SEMANTICS.md) — Waypoint spines
- [CERTIFICATE_LAYER.md](./CERTIFICATE_LAYER.md) — Certificate operations
- [LOAMSPINE_SPECIFICATION.md](./LOAMSPINE_SPECIFICATION.md) — Full specification

---

*LoamSpine: The permanent record that gives memory its meaning.*

