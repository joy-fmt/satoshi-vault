# 🟧 **SatoshiVault Protocol**

**Unlock Bitcoin’s dormant value through decentralized collateralized lending.**

---

## **Overview**

**SatoshiVault** is a decentralized lending protocol built on the **Stacks blockchain**, enabling Bitcoin holders to access liquidity **without selling their BTC**. Users can **deposit BTC as collateral**, borrow stablecoins at competitive rates, and retain full ownership and upside potential until loan repayment.

The protocol enforces **trustless overcollateralization**, ensuring system solvency and protecting lenders through **on-chain liquidation logic**.
It is fully governed by smart contracts—no custodial intermediaries, no centralized control.

---

## **Key Features**

* 💰 **Borrow Against Bitcoin** — Use BTC as collateral to mint or borrow stable assets.
* 🔐 **Trustless Collateralization** — Assets are managed via on-chain rules; no human custody.
* ⚙️ **Dynamic Risk Controls** — Protocol-level collateral ratio and liquidation thresholds.
* 📈 **Integrated Price Oracles** — Secure BTC price feeds for accurate health and liquidation checks.
* 🧮 **Automated Liquidations** — Smart enforcement ensures solvency with minimal user risk.
* 🪙 **Stack-Native Deployment** — Built in **Clarity**, leveraging the Bitcoin-secured Stacks layer.

---

## **System Overview**

The SatoshiVault Protocol comprises **three primary layers**:

1. **User Interaction Layer**

   * Users interact through wallets or dApps to deposit collateral, request loans, or repay them.
   * All interactions trigger Clarity contract calls.

2. **Core Smart Contract Layer**

   * Handles all logic for collateral management, loan issuance, repayment, and liquidation.
   * Maintains global system state, ensures invariant safety, and enforces access control.

3. **Oracle & Governance Layer**

   * Provides up-to-date BTC price feeds.
   * Protocol parameters (e.g., collateral ratio, liquidation threshold) are configurable by the contract owner (governance key).

---

## **Contract Architecture**

| **Component**               | **Purpose**                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Platform Variables**      | Store core protocol parameters such as collateral ratios, thresholds, and system state flags.           |
| **Loan Registry**           | Tracks all loan positions with metadata (borrower, collateral amount, loan size, interest rate, etc.).  |
| **User Index Map**          | Maintains a list of active loan IDs per user for easy lookup.                                           |
| **Collateral Price Feeds**  | Maintains oracle-fed asset price data (BTC and STX).                                                    |
| **Administrative Controls** | Restricted to the contract owner; used for initializing, updating parameters, and managing price feeds. |

---

## **Key Constants**

| Constant         | Description                                                       |
| ---------------- | ----------------------------------------------------------------- |
| `CONTRACT-OWNER` | Authorized address for administrative actions.                    |
| `VALID-ASSETS`   | Assets allowed as collateral (`BTC`, `STX`).                      |
| `ERR-*` Codes    | Well-defined error codes for consistent validation and debugging. |

---

## **Core Data Structures**

### `loans`

Stores loan records:

```clarity
{ 
  borrower: principal,
  collateral-amount: uint,
  loan-amount: uint,
  interest-rate: uint,
  start-height: uint,
  last-interest-calc: uint,
  status: (string-ascii 20)
}
```

### `user-loans`

Indexes user-to-loan relationships:

```clarity
{ user: principal } -> { active-loans: (list 10 uint) }
```

### `collateral-prices`

Holds oracle price data:

```clarity
{ asset: (string-ascii 3) } -> { price: uint }
```

---

## **Key Functions**

### 🔧 **Administrative Functions**

| Function                       | Description                                  |
| ------------------------------ | -------------------------------------------- |
| `initialize-platform`          | Initializes protocol for first-time setup.   |
| `update-collateral-ratio`      | Adjusts system-wide collateralization ratio. |
| `update-liquidation-threshold` | Sets liquidation safety margins.             |
| `update-price-feed`            | Updates oracle-provided asset price data.    |

### 💸 **User Functions**

| Function             | Description                                        |
| -------------------- | -------------------------------------------------- |
| `deposit-collateral` | Lock BTC as collateral within the protocol.        |
| `request-loan`       | Open a loan position against deposited collateral. |
| `repay-loan`         | Repay borrowed funds and reclaim collateral.       |

### 🧮 **Internal Logic**

| Function                     | Description                                                    |
| ---------------------------- | -------------------------------------------------------------- |
| `calculate-collateral-ratio` | Determines loan health based on BTC price and collateral.      |
| `calculate-interest`         | Computes block-based interest accrual.                         |
| `check-liquidation`          | Evaluates and triggers liquidation if thresholds are breached. |
| `liquidate-position`         | Force-closes unhealthy positions to preserve solvency.         |

---

## **Access Control**

* Only the **`CONTRACT-OWNER`** can initialize and configure system parameters.
* All other functions are **permissionless** but rely on correct protocol initialization.
* Authorization checks prevent unauthorized state modifications.

---

## **Data Flow (Simplified)**

1. **Deposit BTC Collateral**
   → `deposit-collateral(amount)`
   → Updates total BTC locked.

2. **Request Loan**
   → `request-loan(collateral, loan-amount)`
   → Validates collateral ratio via oracle price.
   → Records loan data and updates user-loans index.

3. **Repay Loan**
   → `repay-loan(loan-id, amount)`
   → Computes interest and validates repayment.
   → Updates loan status and unlocks collateral.

4. **Liquidation Check (Automated / Triggered)**
   → `check-liquidation(loan-id)`
   → If below threshold → triggers `liquidate-position`.

---

## **Error Handling**

All contract operations employ **Clarity-native `asserts!`** and **typed error codes** for precise revert conditions:

| Error                         | Meaning                               |
| ----------------------------- | ------------------------------------- |
| `ERR-NOT-AUTHORIZED`          | Unauthorized caller.                  |
| `ERR-INSUFFICIENT-COLLATERAL` | Collateral below required ratio.      |
| `ERR-INVALID-AMOUNT`          | Invalid or zero amount.               |
| `ERR-LOAN-NOT-FOUND`          | Loan ID does not exist.               |
| `ERR-INVALID-PRICE`           | Invalid or missing oracle price feed. |

---

## **Security Considerations**

* **Immutable Parameters Post-Init**: Once initialized, only controlled variables can change.
* **Collateralization Enforcement**: Prevents under-collateralized loans at creation.
* **Oracle Validation**: Rejects zero or abnormal price inputs.
* **Access Control Hardening**: Owner-only functions isolated from user calls.

---

## **Deployment & Testing**

**Recommended workflow:**

1. Deploy contract on **Stacks testnet**.
2. Initialize the platform with `initialize-platform`.
3. Feed oracle prices via `update-price-feed`.
4. Test loan flows: `deposit-collateral → request-loan → repay-loan`.
5. Simulate liquidation via price drop and `check-liquidation`.

---

## **Future Extensions**

* 🔄 Integration with cross-chain BTC bridges.
* 🧠 DAO-based governance for parameter tuning.
* 💵 Multi-asset collateralization support.
* 🪩 Automated liquidation bots for market-based recovery.

---

## **License**

MIT License © 2025 — **SatoshiVault Labs**
