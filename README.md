# TrustScore Protocol

**TrustScore** is a next-generation **decentralized identity and reputation protocol** built on Stacks using Clarity. It provides a transparent and objective framework for establishing digital trust in decentralized ecosystems. By combining **self-sovereign identities** with **dynamic, merit-based reputation scoring**, TrustScore enables individuals, applications, and communities to interact in a trust-minimized way.

---

## 🌐 System Overview

The protocol is designed to:

* ✅ Enable **self-sovereign identity creation** without intermediaries.
* ✅ Provide **reputation scoring mechanisms** based on verified actions.
* ✅ Support **time-based decay** to ensure reputation relevancy.
* ✅ Allow **cross-platform reputation verification** for interoperability.
* ✅ Enforce **bounded reputation values** with clear upper and lower thresholds.

TrustScore acts as the **trust layer** across DeFi, governance, DAOs, and community-driven ecosystems where reputation is critical.

---

## ⚙️ Contract Architecture

The contract is structured into **constants, storage maps, error codes, and core functions**:

### **Core Components**

* **Constants**

  * `MAX-REPUTATION-SCORE (u1000)` → Upper bound for trust score.
  * `MIN-REPUTATION-SCORE (u0)` → Lower bound for trust score.
  * `REPUTATION-DECAY-RATE (u10)` → 10% decay applied per period.

* **Errors**

  * Standardized error codes (e.g., `ERR-IDENTITY-EXISTS`, `ERR-INVALID-PARAMETERS`, `ERR-INSUFFICIENT-REPUTATION`) for consistent error handling.

* **Storage**

  * `identities` → Maps a principal to its DID, reputation score, and timestamps.
  * `reputation-actions` → Registry of valid actions and their impact multipliers.

* **Functions**

  * **Identity Management**

    * `create-identity` → Register a DID with starting reputation.
    * `get-reputation` → Read-only view of an identity’s score.
  * **Reputation Management**

    * `update-reputation` → Apply action-based reputation growth.
    * `decay-reputation` → Apply time-based decay for relevancy.
    * `verify-reputation` → Validate if identity meets a threshold.
  * **Initialization**

    * `initialize-reputation-actions` → Seed action multipliers (`governance-vote`, `contract-fulfillment`, `community-contribution`).

---

## 🔄 Data Flow

**Identity Lifecycle & Reputation Updates**

```mermaid
flowchart TD
    A[User creates DID] -->|create-identity| B[Identity stored in contract]
    B -->|update-reputation| C[Reputation Score Increased]
    B -->|decay-reputation| D[Reputation Score Decayed]
    C --> E[Cross-platform verification via verify-reputation]
    D --> E
```

1. **Identity Creation** → User registers DID; contract assigns base reputation.
2. **Reputation Update** → Positive actions update scores via multipliers.
3. **Reputation Decay** → Periodic calls enforce decay to keep scores relevant.
4. **Verification** → Any system can verify a user’s reputation threshold before allowing participation.

---

## 📜 Example Usage

### 1. Create Identity

```clarity
(contract-call? .trustscore create-identity "did:trust:alice")
```

### 2. Update Reputation (e.g., community contribution)

```clarity
(contract-call? .trustscore update-reputation "community-contribution")
```

### 3. Apply Decay

```clarity
(contract-call? .trustscore decay-reputation)
```

### 4. Verify Reputation Threshold

```clarity
(contract-call? .trustscore verify-reputation 'ST123...XYZ u200)
```

---

## 🛡️ Security Considerations

* **Reputation Boundaries** → Enforced via `MAX-REPUTATION-SCORE` and `MIN-REPUTATION-SCORE`.
* **Authorized Ownership** → Reputation updates only apply to `tx-sender`’s identity.
* **Error Handling** → Standard error codes prevent unintended execution.
* **Deterministic Reputation Decay** → Ensures no identity retains permanent high trust without activity.

---

## 🚀 Future Extensions

* 🧩 **Cross-contract reputation bridges** → Export trust score to external dApps.
* 🗳️ **Governance-linked reputation staking** → Weight governance votes by reputation.
* 🔑 **Zero-knowledge proofs** → Allow reputation verification without exposing identity.

---

## 📂 Repository Structure

```
/contracts
  └── trustscore.clar   # Clarity smart contract
README.md               # Protocol overview
```

---

## 📖 License

MIT License. Open for community use, extension, and integration.
