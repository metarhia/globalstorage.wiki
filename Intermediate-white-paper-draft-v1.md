# GlobalStorage Blockchain Architecture

> Intermediate White Paper Draft Version 1.0

## 1. Concept Overview

> GlobalStorage is a modular distributed database for the Web, designed around **JavaScript**, **blockchain integrity**, **local-first sync**, **CRDTs**, and **smart contracts**.

Its goals:
* **Tamper-proof history** using insert-only blockchains.
* **Efficient selective sync** (no redundant history download).
* **Tree-structured node network** with Proof-of-Authority trust.
* **Schema-driven conflict resolution** with CRDTs, CAS, and transactions.
* **Lightweight onboarding** via snapshots and compaction.

## 2. Network Topology

* The network is a **tree of database nodes**.
* Each node has one **mainchain**, with checkpoints every \~5 minutes.
* Each node also stores the **mainchain of its uplink** (if any).
* **Leaf nodes** may go offline; they queue changes until reconnection.
* Nodes can reconfigure:
  - Root ↔ Leaf transitions.
  - Re-parenting requires **continuity proofs**.

## 3. Data Model

* Data is stored in the database, **not in the blockchain**.
* Each record has:
  - **Global ID** (64-char alphabet, flexible length).
  - **Owner, permissions** (owner/group/everyone).
  - **Insert-only history**: each change is a new block in the record’s subchain.
* **Record block hash** = `H(data, prevRecordHash, lastMainchainHash)` ensures append-only tamper detection.

## 4. Mainchain Checkpoints

* Every 5 minutes, node collects events in its **queue order**.
* Hash of all events → checkpoint block → anchored in mainchain.
* This hash is propagated downward to subnodes.
* Downlinks verify uplinks by checking consistency against their own retained history.

## 5. Conflict Resolution

* **Delta-CRDTs** as the primary strategy.
* **Compare-and-Swap (CAS)**, **Last-Writer-Wins (LWW)**, and **counters** also supported.
* Merge strategy defined per **data schema**.
* **Manual merge** supported for types requiring human decision.

## 6. Proof of Authority (PoA)

* Trust flows down the tree:
  - Parent signs and anchors child digests.
  - Child holds its own history of record subchains → detects uplink inconsistencies.
* **Insert-only model** guarantees all record checkpoints can be verified.
* Root node’s authority is pinned; re-parenting validated by continuity proofs.

## 7. Compaction

### Chain Compaction

* **Per-record subchains**:
  - Periodically compact deltas into a **checkpoint state**.
  - Anchor checkpoint in next mainchain epoch.
  - Keep rolling window of deltas; archive older ones.

### CRDT Compaction

* Schema-driven garbage collection:
  - Counters → summed.
  - OR-Sets → drop tombstones older than `gcLag`.
  - LWW → keep only max timestamp.
  - Sequences (RGA) → rebase with translation maps.

### Node-Level Compaction

* Every K epochs, node publishes **state snapshot** `{recordId → stateHash}` anchored in chain.
* Old event logs archived; snapshots + recent deltas serve new devices.

## 8. Transactions & Atomicity

* Different strategies supported, even for single record:
  - **Locking**
  - **Locking with rollback on timeout**
  - **CRDT merges**
  - **CAS operations**
  - **LWW updates**
* Multi-record transactions:
  - If all records under same node → lock + commit.
  - Cross-node transactions require **nearest common ancestor node** or **Saga compensation model**.

## 9. Subscription & Delivery

* Clients subscribe to records/collections.
* Node maintains **per-client queues** (including offline).
* Delivery guarantees:
  - Idempotent frames with `(epochId, offset, deliveryId)`.
  - Queues trimmed after client acknowledges or when max retention exceeded.
* If client is too far behind → resync via snapshot.

## 10. Open Questions Before Version 1 release

* **Proof structure**
  - Current design: single queue → hash.
  - Needed: inclusion proofs (Merkle/MMR) for lightweight verification.
* **Re-parenting safety**
  - Define exact protocol for continuity proofs and rejection of equivocation.
* **Equivocation detection**
  - Require **signed epoch headers** from all children; define how duplicates are published and rejected.
* **Bootstrap / trust distribution**
  - Who publishes snapshots? How often? Who signs them? Root only, or every uplink?
* **Subscription limits**
  - Policy for offline clients (how long to keep queues, fallback to snapshot).
* **Transaction semantics**
  - Define precisely:
     - CAS failure behavior.
     - Timeout/rollback semantics.
     - Cross-node coordination rules.
* **Indices as records**
  - Clear specification for secondary indices as CRDT maps/sets, anchored like normal records.
