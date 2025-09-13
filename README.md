# BitLend Protocol

**A Bitcoin-native lending protocol powered by Stacks & Clarity**
Unlock liquidity from your BTC-backed STX assets without selling, through trustless over-collateralized loans and an automated liquidation engine.

---

## 🧠 System Overview

**BitLend** is a decentralized lending and borrowing protocol built on **Stacks**, leveraging the security of Bitcoin and programmable capabilities of Clarity smart contracts. BitLend enables users to **deposit STX as collateral**, **borrow STX against it**, and maintain exposure to the upside of their assets.

The protocol is designed to optimize capital efficiency while ensuring system solvency through automated risk management, real-time interest computation, and decentralized liquidation mechanics.

---

## 🏛 Contract Architecture

| Component                  | Type       | Description                                                             |
| -------------------------- | ---------- | ----------------------------------------------------------------------- |
| `loans`                    | `map`      | Tracks individual loan positions (per-loan basis, future extensibility) |
| `user-positions`           | `map`      | Aggregated view per user: total collateral, borrowed, and active loans  |
| `minimum-collateral-ratio` | `variable` | System-wide minimum required collateral ratio (default: 150%)           |
| `liquidation-threshold`    | `variable` | Collateral ratio below which liquidation is permitted (default: 130%)   |
| `protocol-fee`             | `variable` | System fee on loan actions (default: 1%)                                |
| `total-deposits`           | `variable` | Global STX collateral count                                             |
| `total-borrows`            | `variable` | Global STX borrowed from protocol                                       |

---

## ⚙️ Core Features

* ✅ **Over-Collateralized Loans**
  Users deposit STX and borrow a smaller amount against it, ensuring system safety.

* 🧮 **Real-Time Collateral Ratio Validation**
  All borrow and withdraw operations validate updated collateral ratios using deterministic Clarity logic.

* 🔁 **Dynamic Governance**
  Protocol parameters such as minimum collateral ratio, liquidation threshold, and fees can be updated by the contract owner.

* 🔒 **Self-Contained Liquidation Mechanism**
  Accounts below the liquidation threshold can be trustlessly liquidated by external actors, incentivized via direct transfer of collateral.

* 📈 **Interest Computation Engine** *(Planned)*
  Placeholder for block-based interest accrual using `calculate-interest`.

* 🛡 **MEV-Resistant Liquidation Flow**
  All liquidations must be externally initiated and follow strict ratio checks.

---

## 🔄 Data Flow Summary

### 1. **Deposit Collateral**

* `deposit()` checks STX balance of sender and transfers funds into the contract.
* Updates `user-positions` and `total-deposits`.

### 2. **Borrow STX**

* `borrow(amount)` validates that post-borrow collateral ratio is above the minimum.
* Transfers borrowed STX to the user, updates `user-positions` and `total-borrows`.

### 3. **Repay Loan**

* `repay(amount)` decreases the user’s borrowed balance.
* Increases protocol reserves and updates global state.

### 4. **Withdraw Collateral**

* `withdraw(amount)` only allowed if user’s new collateral ratio remains healthy.
* Transfers STX back to the user and updates state.

### 5. **Liquidation**

* `liquidate(user)` triggers when a position’s collateral ratio falls below the threshold.
* Entire collateral is transferred to the liquidator.
* Position is deleted; global debt and deposits are updated.

---

## 🛠 Admin / Governance Functions

* `set-minimum-collateral-ratio(new-ratio)`
  Range: `110%`–`500%`
  Owner-controlled safeguard to increase capital efficiency or protect solvency.

* `set-liquidation-threshold(new-threshold)`
  Must be less than or equal to the minimum collateral ratio.

* `set-protocol-fee(new-fee)`
  Up to 10%, affects all borrow/repay operations.

---

## 📖 Read-Only Functions

* `get-user-position(user)`
  Returns current total collateral, borrowed amount, and loan count.

* `get-protocol-stats()`
  Returns aggregate protocol-level statistics and parameters.

---

## 📐 Smart Contract Design Principles

* **Clarity-Safe Operations**: All logic is predictable and deterministic.
* **Upgradability via Governance**: Configurable parameters are mutable under strict authorization.
* **Gas Efficient**: Minimal reliance on nested operations; simple and readable structure.
* **Security-First**: Strict collateral checks, enforced liquidation boundaries, and defensive programming (`asserts!`, `unwrap!`, `try!`).

---

## 🔍 Future Enhancements

* ✅ **Multi-loan support** (loan IDs are already part of the `loans` map structure).
* 📈 **Interest accrual per block** (currently implemented in `calculate-interest`, not yet connected to borrow/repay).
* 🪙 **Tokenized Loan Positions (NFTs)** for composability.
* ⚖️ **Auction-based Liquidation Module** to improve capital efficiency.
* 🧠 **Decentralized Governance DAO** replacing contract-owner controls.

---

## 🔐 Security Considerations

* No external price oracles – relies on over-collateralization instead.
* Protocol fee cap prevents governance abuse.
* All state-modifying functions include bounds validation and ownership checks.

---

## 🧾 License & Disclaimer

BitLend is released under an open-source license. Use at your own risk. This protocol is experimental and unaudited. Always exercise caution with on-chain financial applications.

---

## 👨‍💻 Author & Maintainer

**BitLend Protocol**
Developed by a senior Clarity engineer with deep experience in Stacks-based financial primitives.
For contributions, discussions, or audits – open a PR or reach out via the Stacks developer community.
