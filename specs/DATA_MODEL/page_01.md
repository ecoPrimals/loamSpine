<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# LoamSpine — Data Model Specification

**Version**: 1.0.0  
**Status**: Active  
**Last Updated**: December 22, 2025

---

## 1. Overview

This document defines the core data structures of LoamSpine: the Entry, Spine, and Chain types that form the foundation of the permanent ledger.

---

## 2. Content Addressing

All LoamSpine data structures use Blake3 for content addressing:

```rust
use blake3::Hasher;

/// 32-byte content hash
pub type ContentHash = [u8; 32];

/// Entry hash (Blake3 of canonical entry)
pub type EntryHash = ContentHash;

/// Spine identifier (UUID v7 for time-ordering)
pub type SpineId = uuid::Uuid;

/// Certificate identifier (UUID v7)
pub type CertificateId = uuid::Uuid;

/// Compute Blake3 hash of bytes
pub fn hash_bytes(data: &[u8]) -> ContentHash {
    blake3::hash(data).into()
}
```

---

## 3. Entry Structure

An Entry is a single, immutable record in a LoamSpine.

### 3.1 Core Definition

```rust
use serde::{Deserialize, Serialize};

/// A single entry in a LoamSpine
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Entry {
    // === Identity ===
    
    /// Entry hash (computed, not serialized in canonical form)
    #[serde(skip)]
    hash: Option<EntryHash>,
    
    // === Chain Links ===
    
    /// Sequential index within this spine (0 for genesis)
    pub index: u64,
    
    /// Hash of the previous entry (None for genesis)
    pub previous: Option<EntryHash>,
    
    // === Metadata ===
    
    /// Timestamp of commitment (nanoseconds since epoch)
    pub timestamp: u64,
    
    /// The agent committing this entry (BearDog DID)
    pub committer: Did,
    
    // === Content ===
    
    /// Entry type
    pub entry_type: EntryType,
    
    /// Optional payload reference (content-addressed)
    pub payload: Option<PayloadRef>,
    
    /// Inline metadata
    pub metadata: HashMap<String, Value>,
    
    // === Cryptographic ===
    
    /// Cryptographic signature from committer
    pub signature: Signature,
    
    /// Additional attestations (witnesses, validators)
    pub attestations: Vec<Attestation>,
}

impl Entry {
    /// Compute the entry hash (Blake3 of canonical form)
    pub fn compute_hash(&self) -> EntryHash {
        let canonical = self.to_canonical_bytes();
        hash_bytes(&canonical)
    }
    
    /// Get or compute the entry hash
    pub fn hash(&mut self) -> EntryHash {
        if let Some(hash) = self.hash {
            hash
        } else {
            let hash = self.compute_hash();
            self.hash = Some(hash);
            hash
        }
    }
    
    /// Serialize to canonical bytes (for hashing)
    /// Excludes the hash field itself
    pub fn to_canonical_bytes(&self) -> Vec<u8> {
        let canonical = CanonicalEntry {
            index: self.index,
            previous: self.previous,
            timestamp: self.timestamp,
            committer: self.committer.clone(),
            entry_type: self.entry_type.clone(),
            payload: self.payload.clone(),
            metadata: self.metadata.clone(),
            signature: self.signature.clone(),
            attestations: self.attestations.clone(),
        };
        
        let mut buf = Vec::new();
        ciborium::into_writer(&canonical, &mut buf)
            .expect("Entry serialization cannot fail");
        buf
    }
    
    /// Check if this is a genesis entry
    pub fn is_genesis(&self) -> bool {
        self.index == 0 && self.previous.is_none()
    }
    
    /// Verify the entry signature
    pub async fn verify_signature(&self, beardog: &impl BearDogClient) -> Result<bool, LoamError> {
        let data_to_sign = self.to_signable_bytes();
        beardog.verify_signature(&data_to_sign, &self.signature, &self.committer).await
    }
    
    /// Get bytes that are signed (excludes signature and attestations)
    fn to_signable_bytes(&self) -> Vec<u8> {
        let signable = SignableEntry {
            index: self.index,
            previous: self.previous,
            timestamp: self.timestamp,
            committer: self.committer.clone(),
            entry_type: self.entry_type.clone(),
            payload: self.payload.clone(),
            metadata: self.metadata.clone(),
        };
        
        let mut buf = Vec::new();
        ciborium::into_writer(&signable, &mut buf)
            .expect("Signable serialization cannot fail");
        buf
    }
}
```

### 3.2 Entry Types

```rust
/// Types of entries that can be committed to LoamSpine
#[derive(Clone, Debug, Serialize, Deserialize)]
#[non_exhaustive]
pub enum EntryType {
    // === Spine Lifecycle ===
    
    /// Genesis entry (first in spine)
    Genesis {
        spine_id: SpineId,
        owner: Did,
        config: SpineConfig,
    },
    
    /// Spine metadata update
    MetadataUpdate {
        field: MetadataField,
        value: Value,
    },
    
    /// Spine sealed (no more entries)
    SpineSealed {
        reason: Option<String>,
    },
    
    // === RhizoCrypt Integration ===
    
    /// Dehydrated RhizoCrypt session
    SessionCommit {
        session_id: SessionId,
        session_type: SessionType,
        merkle_root: MerkleRoot,
        summary: DehydrationSummary,
    },
    
    // === Data Anchoring ===
    
    /// Anchor a content hash
    DataAnchor {
        data_hash: ContentHash,
        mime_type: Option<String>,
        size: u64,
    },
    
    /// SweetGrass Braid commitment
    BraidCommit {
        braid_id: BraidId,
        braid_hash: ContentHash,
        subject_hash: ContentHash,
    },
    
    // === Certificate Operations ===
    
    /// Mint a new certificate
    CertificateMint {
        cert_id: CertificateId,
        cert_type: CertificateType,
        initial_owner: Did,
        metadata: CertificateMetadata,
    },
    
    /// Transfer certificate ownership
    CertificateTransfer {
        cert_id: CertificateId,
        from: Did,
        to: Did,
        conditions: Option<TransferConditions>,
    },
    
    /// Loan certificate (temporary transfer)
    CertificateLoan {
        cert_id: CertificateId,
        lender: Did,
        borrower: Did,
        terms: LoanTerms,
    },
    
    /// Return loaned certificate
    CertificateReturn {
        cert_id: CertificateId,
        loan_entry: EntryHash,
        usage_summary: Option<UsageSummary>,
    },
    
    // === Slice Operations ===
    
    /// Slice checked out (borrowed state leaves)
    SliceCheckout {
        slice_id: SliceId,
        session_id: SessionId,
        mode: SliceMode,
        terms: Option<SliceTerms>,
    },
    
    /// Slice anchored at this spine (waypoint)
    SliceAnchor {
        slice_id: SliceId,
        origin_spine: SpineId,
        origin_entry: EntryHash,
        terms: SliceTerms,
    },
    
    /// Slice operation at waypoint
    SliceOperation {
        slice_id: SliceId,
        operation: SliceOperationType,
        payload: Option<PayloadRef>,
    },
    
    /// Slice departing waypoint
    SliceDeparture {
        slice_id: SliceId,
        reason: DepartureReason,
        summary: WaypointSummary,
    },
    
    /// Slice returned to origin
    SliceReturn {
        slice_id: SliceId,
        checkout_entry: EntryHash,
        waypoint_spine: Option<SpineId>,
        waypoint_summary: Option<WaypointSummary>,
    },
    
    // === Recursive Stacking ===
    
    /// Reference to another spine's entry
    SpineReference {
        referenced_spine: SpineId,
        referenced_entry: EntryHash,
        reference_type: ReferenceType,
    },
    
    /// Rollup of multiple entries
    Rollup {
        start_index: u64,
        end_index: u64,
        rollup_hash: ContentHash,
        summary: RollupSummary,
    },
    
    // === External Anchors (Implemented) ===
    
    /// Anchor spine state to an external verifiable ledger.
    /// loamSpine records the receipt; submission delegated to a "chain-anchor" primal.
    PublicChainAnchor {
        anchor_target: AnchorTarget,
        state_hash: ContentHash,
        tx_ref: String,
        block_height: u64,
        anchor_timestamp: Timestamp,
        aggregate_root: Option<ContentHash>,      // batch Merkle root (if aggregated)
        inclusion_proof: Option<AggregateInclusionProof>,  // Merkle path to aggregate root
    },
    
    // === Attestations ===
    
    /// Third-party attestation
    Attestation {
        subject_entry: EntryHash,
        attestation_type: AttestationType,
        claim: Claim,
    },
    
    /// Revocation of previous entry
    Revocation {
        revoked_entry: EntryHash,
        reason: RevocationReason,
    },
    
    // === Custom ===
    
    Custom {
        type_uri: String,
        payload: Vec<u8>,
    },
}

impl EntryType {
    /// Get the domain for this entry type
    pub fn domain(&self) -> &'static str {
        match self {
            Self::Genesis { .. } | Self::MetadataUpdate { .. } | Self::SpineSealed { .. } => "spine",
            Self::SessionCommit { .. } => "rhizocrypt",
            Self::DataAnchor { .. } | Self::BraidCommit { .. } => "data",
            Self::CertificateMint { .. } | Self::CertificateTransfer { .. } | 
            Self::CertificateLoan { .. } | Self::CertificateReturn { .. } => "certificate",
            Self::SliceCheckout { .. } | Self::SliceAnchor { .. } | 
            Self::SliceOperation { .. } | Self::SliceDeparture { .. } | 
            Self::SliceReturn { .. } => "slice",
            Self::SpineReference { .. } | Self::Rollup { .. } => "stacking",
            Self::PublicChainAnchor { .. } => "external",
            Self::Attestation { .. } | Self::Revocation { .. } => "attestation",
            Self::Custom { .. } => "custom",
        }
    }
    
    /// Check if this entry type is allowed in a waypoint spine
    pub fn allowed_in_waypoint(&self) -> bool {
        matches!(
            self,
            Self::Genesis { .. } |
            Self::SliceAnchor { .. } |
            Self::SliceOperation { .. } |
            Self::SliceDeparture { .. }
        )
    }
}
```

### 3.3 Entry Builder

```rust
/// Builder for creating entries
pub struct EntryBuilder {
    entry_type: EntryType,
    payload: Option<PayloadRef>,
    metadata: HashMap<String, Value>,
    attestations: Vec<Attestation>,
}

impl EntryBuilder {
    /// Create a new builder with required entry type
    pub fn new(entry_type: EntryType) -> Self {
        Self {
            entry_type,
            payload: None,
            metadata: HashMap::new(),
            attestations: Vec::new(),
        }
    }
    
    /// Set the payload reference
    pub fn with_payload(mut self, payload: PayloadRef) -> Self {
        self.payload = Some(payload);
        self
    }
    
    /// Add metadata
    pub fn with_metadata(mut self, key: impl Into<String>, value: impl Into<Value>) -> Self {
        self.metadata.insert(key.into(), value.into());
        self
    }
    
    /// Add an attestation
    pub fn with_attestation(mut self, attestation: Attestation) -> Self {
        self.attestations.push(attestation);
        self
    }
    
    /// Build the entry (requires spine context for index/previous/committer)
    pub async fn build(
        self,
        spine: &Spine,
        committer: Did,
        signer: &impl Signer,
    ) -> Result<Entry, LoamError> {
        let previous = spine.tip();
        let index = spine.height();
        let timestamp = current_timestamp_nanos();
        
        // Create entry without signature
        let mut entry = Entry {
            hash: None,
            index,
            previous,
            timestamp,
            committer: committer.clone(),
            entry_type: self.entry_type,
            payload: self.payload,
            metadata: self.metadata,
            signature: Signature::default(),
            attestations: self.attestations,
        };
        
        // Sign entry
        let signable = entry.to_signable_bytes();
        entry.signature = signer.sign(&signable).await?;
        
        Ok(entry)
    }
}
```

---

## 4. Spine Structure

A Spine is a linear chain of entries with common ownership.

### 4.1 Core Definition

```rust
/// A LoamSpine (linear chain of entries)
#[derive(Clone, Debug)]
pub struct Spine {
    // === Identity ===
    
    /// Unique spine identifier
    pub id: SpineId,
    
    /// Human-readable spine name
    pub name: Option<String>,
    
    // === Ownership ===
    
    /// Spine owner (can transfer ownership)
    pub owner: Did,
    
    // === Configuration ===
    
    /// Spine type
    pub spine_type: SpineType,
    
    /// Spine configuration
    pub config: SpineConfig,
    
    // === Chain State ===
    
    /// Genesis entry hash
    pub genesis: EntryHash,
    
    /// Current tip (latest entry hash)
    pub tip: EntryHash,
    
    /// Current height (number of entries)
    pub height: u64,
    
    // === Metadata ===
    
    /// Creation timestamp
    pub created_at: u64,
    
    /// Last update timestamp
    pub updated_at: u64,
    
    /// Spine state
    pub state: SpineState,
    
    /// Custom metadata
    pub metadata: HashMap<String, Value>,
}

/// Spine type
#[derive(Clone, Debug, Serialize, Deserialize, PartialEq, Eq)]
pub enum SpineType {
    /// Personal history
    Personal,
    
    /// Professional/work spine
    Professional,
    
    /// Community shared spine
    Community {
        community_id: String,
    },
    
    /// Waypoint for borrowed state
    Waypoint {
        max_anchor_depth: Option<u32>,
    },
    
    /// Public, globally verifiable
    Public,
    
    /// Custom type
    Custom {
        type_name: String,
    },
}

/// Spine state
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum SpineState {
    /// Actively accepting entries
    Active,
    
    /// Temporarily frozen
    Frozen {
        reason: String,
        until: Option<u64>,
    },
    
    /// Permanently sealed (read-only)
    Sealed {
        sealed_at: u64,
        final_entry: EntryHash,
    },
    
    /// Archived (cold storage)
    Archived {
        archived_at: u64,
        archive_location: String,
    },
}

impl SpineState {
    /// Check if spine is accepting entries
    pub fn is_active(&self) -> bool {
        matches!(self, Self::Active)
    }
    
    /// Check if spine is terminal (sealed or archived)
    pub fn is_terminal(&self) -> bool {
        matches!(self, Self::Sealed { .. } | Self::Archived { .. })
    }
}
```

### 4.2 Spine Configuration

```rust
/// Spine configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SpineConfig {
    // === Replication ===
    
    /// Replication policy
    pub replication: ReplicationPolicy,
    
    // === Access Control ===
    
    /// Who can read this spine
    pub read_access: AccessPolicy,
    
    /// Who can write to this spine
    pub write_access: AccessPolicy,
    
    /// Who can administer this spine
    pub admin_access: AccessPolicy,
    
    // === Attestations ===
    
    /// Required attestations for certain entry types
    pub attestation_requirements: AttestationRequirements,
    
    // === Rollups ===
    
    /// Automatic rollup after N entries
    pub auto_rollup_threshold: Option<u64>,
    
    /// Rollup compression level
    pub rollup_compression: CompressionLevel,
    
    // === Retention ===
    
    /// Retention policy
    pub retention: RetentionPolicy,
    
    // === Waypoint (if waypoint spine) ===
    
    /// Waypoint-specific configuration
    pub waypoint: Option<WaypointConfig>,
}

/// Replication policy
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum ReplicationPolicy {
    /// No replication
    None,
    
    /// Replicate to specific peers
    Peers {
        peers: Vec<PeerId>,
        min_copies: usize,
    },
    
    /// Replicate within federation
    Federation {
        min_copies: usize,
        prefer_geographic_distribution: bool,
    },
    
    /// Full replication to all federation members
    Full,
}

/// Access policy
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum AccessPolicy {
    /// Only owner
    Owner,
    
    /// Owner and specific DIDs
    AllowList(Vec<Did>),
    
    /// Anyone except specific DIDs
    DenyList(Vec<Did>),
    
    /// Public (anyone)
    Public,
    
    /// Based on BearDog capability
    Capability(String),
}

/// Waypoint-specific configuration
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct WaypointConfig {
    /// Can this waypoint anchor slices from other spines
    pub accept_anchors: bool,
    
    /// Maximum concurrent anchored slices
    pub max_anchored_slices: Option<usize>,
    
    /// Maximum anchor depth (for re-lending)
    pub max_anchor_depth: Option<u32>,
    
    /// Allowed origin spines (None = any)
    pub allowed_origins: Option<Vec<SpineId>>,
    
    /// Propagation policy to origin
    pub propagation_policy: PropagationPolicy,
}
```

### 4.3 Spine Builder

```rust
/// Builder for creating spines
pub struct SpineBuilder {
    name: Option<String>,
    spine_type: SpineType,
    config: SpineConfig,
    metadata: HashMap<String, Value>,
}

impl SpineBuilder {
    /// Create a new spine builder
    pub fn new(spine_type: SpineType) -> Self {
        Self {
            name: None,
            spine_type,
            config: SpineConfig::default(),
            metadata: HashMap::new(),
        }
    }
    
    /// Create a personal spine
    pub fn personal() -> Self {
        Self::new(SpineType::Personal)
    }
    
    /// Create a waypoint spine
    pub fn waypoint() -> Self {
        Self::new(SpineType::Waypoint {
            max_anchor_depth: Some(3),
        })
    }
    
    /// Set spine name
    pub fn with_name(mut self, name: impl Into<String>) -> Self {
        self.name = Some(name.into());
        self
    }
    
    /// Set replication policy
    pub fn with_replication(mut self, policy: ReplicationPolicy) -> Self {
        self.config.replication = policy;
        self
    }
    
    /// Set read access
    pub fn with_read_access(mut self, policy: AccessPolicy) -> Self {
        self.config.read_access = policy;
        self
    }
    
    /// Build the spine (creates genesis entry)
    pub async fn build(
        self,
        owner: Did,
        signer: &impl Signer,
    ) -> Result<(Spine, Entry), LoamError> {
        let spine_id = SpineId::now_v7();
        let created_at = current_timestamp_nanos();
        
        // Create genesis entry
        let genesis_type = EntryType::Genesis {
            spine_id,
            owner: owner.clone(),
            config: self.config.clone(),
        };
        
        // Sign genesis entry
        let genesis_entry = create_genesis_entry(
            genesis_type,
            owner.clone(),
            signer,
        ).await?;
        
        let genesis_hash = genesis_entry.compute_hash();
        
        let spine = Spine {
            id: spine_id,
            name: self.name,
            owner,
            spine_type: self.spine_type,
            config: self.config,
            genesis: genesis_hash,
            tip: genesis_hash,
            height: 1,
            created_at,
            updated_at: created_at,
            state: SpineState::Active,
            metadata: self.metadata,
        };
        
        Ok((spine, genesis_entry))
    }
}
```

---

## 5. Certificate Structure

Certificates are memory-bound objects with ownership and history.

### 5.1 Core Definition

```rust
/// A Loam Certificate (memory-bound object)
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Certificate {
    // === Identity ===
    
    /// Unique certificate ID
    pub id: CertificateId,
    
    /// Certificate type
    pub cert_type: CertificateType,
    
    // === Ownership ===
    
    /// Current owner
    pub owner: Did,
    
    /// Current holder (if loaned, different from owner)
    pub holder: Option<Did>,
    
    // === Provenance ===
    
    /// Spine where certificate was minted
    pub mint_spine: SpineId,
    
    /// Mint entry hash
    pub mint_entry: EntryHash,
    
    /// Current spine (where certificate currently lives)
    pub current_spine: SpineId,
    
    /// Current entry hash (latest state)
    pub current_entry: EntryHash,
    
    // === History ===
    
    /// Transfer count
    pub transfer_count: u64,
    
    /// Loan status
    pub loan_status: Option<LoanStatus>,
    
    // === Metadata ===
    
    /// Certificate metadata
    pub metadata: CertificateMetadata,
    
    /// Creation timestamp
    pub created_at: u64,
    
    /// Last update timestamp
    pub updated_at: u64,
}

/// Certificate type
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum CertificateType {
    // === Digital Ownership ===
    DigitalGameKey {
        platform: String,
        game_id: String,
    },
    
    DigitalCollectible {
        collection: String,
        item_id: String,
        rarity: Option<String>,
    },
    
    DigitalLicense {
        software: String,
        license_type: String,
        seats: Option<u32>,
    },
    
    // === Physical Ownership ===
    VehicleTitle {
        vin: String,
        make: String,
        model: String,
        year: u32,
    },
    
    PropertyDeed {
        parcel_id: String,
        address: String,
        jurisdiction: String,
    },
    
    // === Credentials ===
    AcademicDegree {
        institution: String,
        degree: String,
        field: String,
        year: u32,
    },
    
    ProfessionalLicense {
        authority: String,
        license_type: String,
        license_number: String,
    },
    
    Certification {
        issuer: String,
        cert_name: String,
        expires: Option<u64>,
    },
    
    // === Provenance ===
    ArtworkProvenance {
        artist: String,
        title: String,
        medium: String,
        year: Option<u32>,
    },
    
    BiologicalSample {
        sample_type: String,
        origin: String,
        collection_date: u64,
    },
    
    // === Custom ===
    Custom {
        type_uri: String,
    },
}

/// Certificate metadata
#[derive(Clone, Debug, Serialize, Deserialize, Default)]
pub struct CertificateMetadata {
    /// Display name
    pub name: Option<String>,
    
    /// Description
    pub description: Option<String>,
    
    /// Image reference
    pub image: Option<PayloadRef>,
    
    /// Custom attributes
    pub attributes: HashMap<String, Value>,
    
    /// External links
    pub links: Vec<ExternalLink>,
}

/// Loan status
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct LoanStatus {
    /// Loan entry hash
    pub loan_entry: EntryHash,
    
    /// Borrower DID
    pub borrower: Did,
    
    /// Loan terms
    pub terms: LoanTerms,
    
    /// Loan start time
    pub started_at: u64,
    
    /// Expected return time
    pub expires_at: Option<u64>,
    
    /// Waypoint spine (if anchored)
    pub waypoint_spine: Option<SpineId>,
}
```

### 5.2 Certificate History

```rust
/// Certificate ownership record
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct OwnershipRecord {
    /// Owner at this point
    pub owner: Did,
    
    /// Entry that established ownership
    pub entry: EntryHash,
    
    /// Spine where entry exists
    pub spine: SpineId,
    
    /// Ownership start time
    pub from: u64,
    
    /// Ownership end time (None if current)
    pub until: Option<u64>,
    
    /// How ownership was acquired
    pub acquisition: AcquisitionType,
}

/// How ownership was acquired
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum AcquisitionType {
    /// Original mint
    Mint,
    
    /// Transfer from previous owner
    Transfer { from: Did },
    
    /// Inherited (original owner dissolved)
    Inherited { from: Did },
    
    /// Returned from loan
    LoanReturn { borrower: Did },
