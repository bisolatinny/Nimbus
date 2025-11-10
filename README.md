# Nimbus - Airdrop Distribution Smart Contract (Clarity)

## Overview

This Clarity smart contract implements a **secure and flexible airdrop token distribution system** on the **Stacks blockchain**. It allows a contract owner to manage eligible recipients, configure airdrop parameters, enable tiered rewards, and reclaim unclaimed tokens after a defined period.

It also includes **pause/resume controls**, **emergency withdrawal timelocks**, and **event logging** for full transparency and control.

---

## ✨ Key Features

### 🔐 Admin Controls

* **Owner-only access** for configuration and emergency functions.
* **Add/remove eligible recipients** individually or in bulk.
* **Update airdrop parameters** such as distribution amount and reclaim period.

### 💰 Airdrop Distribution

* Recipients can **claim their tokens** if eligible.
* Support for **tiered airdrop claims** using multipliers.
* Prevents multiple claims per address.

### 🕒 Token Management

* **Reclaim unclaimed tokens** after the reclaim period ends.
* **Emergency withdrawal system** with a built-in **timelock (24h)** to protect against misuse.

### ⏸️ Pause & Resume

* Temporarily **pause** and **resume** the airdrop distribution.
* Automatically disables claims while paused.

### 📜 Event Logging

* Every major action (claim, add recipient, pause, etc.) logs an **on-chain event**.
* Events stored in a `contract-events` map for retrieval.

---

## 🧩 Contract Structure

### Constants

Define reusable error codes, configuration values, and initial state variables.

| Constant         | Description                                                                    |
| ---------------- | ------------------------------------------------------------------------------ |
| `CONTRACT-OWNER` | Deployer address (set to `tx-sender`)                                          |
| `TIMELOCK-DELAY` | 24-hour timelock delay (in blocks)                                             |
| Error Codes      | Human-readable constants for revert messages (e.g. `ERROR-NOT-CONTRACT-OWNER`) |

---

### Data Variables

| Variable                       | Type   | Description                                            |
| ------------------------------ | ------ | ------------------------------------------------------ |
| `is-airdrop-active`            | `bool` | Determines if the airdrop is active                    |
| `is-paused`                    | `bool` | Paused state of the contract                           |
| `emergency-timelock`           | `uint` | Block height when emergency withdrawal can be executed |
| `total-tokens-distributed`     | `uint` | Total tokens successfully claimed                      |
| `airdrop-amount-per-recipient` | `uint` | Fixed base airdrop amount per recipient                |
| `airdrop-start-block`          | `uint` | Start block of the airdrop campaign                    |
| `reclaim-period-length`        | `uint` | Period after which unclaimed tokens can be reclaimed   |

---

### Data Maps

| Map                           | Key         | Value                | Description                      |
| ----------------------------- | ----------- | -------------------- | -------------------------------- |
| `eligible-airdrop-recipients` | `principal` | `bool`               | Tracks eligible wallets          |
| `claimed-airdrop-amounts`     | `principal` | `uint`               | Tracks claimed tokens per wallet |
| `contract-events`             | `uint`      | `{event-type, data}` | Stores all logged events         |
| `tier-multipliers`            | `uint`      | `uint`               | Tier-level → multiplier mapping  |

---

### Token Definition

```clarity
(define-fungible-token airdrop-distribution-token)
```

A custom fungible token used for all airdrop operations.

---

## ⚙️ Core Functions

### 🧑‍💼 Admin Functions

* `add-eligible-recipient(principal)`
* `remove-eligible-recipient(principal)`
* `bulk-add-eligible-recipients(list 200 principal)`
* `update-airdrop-amount(uint)`
* `update-reclaim-period(uint)`

### 🪙 Airdrop Functions

* `claim-airdrop-tokens()`
* `claim-tiered-airdrop(uint tier-level)`

### 🔥 Token Management

* `reclaim-unclaimed-tokens()`
* `set-tier-multiplier(uint tier-level, uint multiplier)`

### 🚨 Emergency Controls

* `initiate-emergency-withdrawal()`
* `execute-emergency-withdrawal(principal)`

### ⏸️ Pause / Resume

* `pause-airdrop()`
* `resume-airdrop()`

---

## 🔍 Read-Only Functions

| Function                                   | Description                             |
| ------------------------------------------ | --------------------------------------- |
| `get-airdrop-active-status()`              | Returns if the airdrop is active        |
| `get-pause-status()`                       | Returns if the contract is paused       |
| `get-tier-multiplier(uint)`                | Returns the multiplier for a given tier |
| `get-emergency-timelock()`                 | Returns emergency timelock height       |
| `is-recipient-eligible(principal)`         | Checks if recipient can claim           |
| `has-recipient-claimed-airdrop(principal)` | Checks if user has claimed              |
| `get-recipient-claimed-amount(principal)`  | Returns total claimed amount            |
| `get-total-tokens-distributed()`           | Returns total tokens distributed        |
| `get-airdrop-amount-per-recipient()`       | Returns base airdrop amount             |
| `get-reclaim-period()`                     | Returns reclaim period in blocks        |
| `get-airdrop-start-block()`                | Returns airdrop start block             |
| `get-event(uint)`                          | Fetches event by ID                     |

---

## 🚀 Deployment

1. **Deploy the contract** to the Stacks blockchain (e.g., using [Clarinet](https://docs.hiro.so/clarinet/)).
2. The deployer becomes the `CONTRACT-OWNER`.
3. On deployment, the contract **mints 1,000,000,000 tokens** to the owner:

   ```clarity
   (ft-mint? airdrop-distribution-token u1000000000 CONTRACT-OWNER)
   ```
4. The owner can now:

   * Add recipients
   * Set airdrop amounts
   * Start accepting claims

---

## 🧠 Example Usage

### Add a Recipient

```clarity
(contract-call? .airdrop add-eligible-recipient 'ST1234...')
```

### Claim Tokens

```clarity
(contract-call? .airdrop claim-airdrop-tokens)
```

### Claim Tiered Tokens

```clarity
(contract-call? .airdrop claim-tiered-airdrop u2)
```

### Pause Distribution

```clarity
(contract-call? .airdrop pause-airdrop)
```

### Reclaim Unclaimed Tokens

```clarity
(contract-call? .airdrop reclaim-unclaimed-tokens)
```

---

## ⚠️ Security Features

* **Owner verification** for all sensitive actions.
* **Timelock** before emergency withdrawals can execute.
* **Prevention of double claims** via `claimed-airdrop-amounts` map.
* **Pause mechanism** halts all airdrop activity instantly.
* **Event logging** ensures auditability.

---

