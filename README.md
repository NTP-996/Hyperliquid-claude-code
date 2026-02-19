# Hyperliquid-claude-code
Research on Hyperliquid with Claude Code
# Hyperliquid Infrastructure: Reverse-Engineered Architecture

> **Disclaimer**: This document is reverse-engineered from publicly available GitHub repositories under `hyperliquid-dex/`. The core consensus and execution engine (`hl-node`) is **closed-source** and distributed as pre-compiled binaries. Sections marked with `[INFORMED ASSUMPTION]` are reasoned inferences based on observable patterns, FAANG-grade engineering principles, and academic CS fundamentals.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Repository Map](#2-repository-map)
3. [HyperBFT: Consensus Layer](#3-hyperbft-consensus-layer)
4. [HyperCore: L1 Execution Layer](#4-hypercore-l1-execution-layer)
5. [HyperEVM: EVM Execution Environment](#5-hyperevm-evm-execution-environment)
6. [Bridge Architecture](#6-bridge-architecture)
7. [Data Pipeline & Analytics](#7-data-pipeline--analytics)
8. [Code Patterns & Engineering Practices](#8-code-patterns--engineering-practices)
9. [Informed Assumptions & Design Rationale](#9-informed-assumptions--design-rationale)
10. [Blockchain Trilemma & Decentralization Assessment](#10-blockchain-trilemma--decentralization-assessment)
11. [Revenue Model](#11-revenue-model)

---

## 1. System Overview

Hyperliquid is a high-performance perpetual futures and spot DEX built on a custom L1 blockchain. The architecture is a three-layer stack:

```
                    External Users / Traders
                           |
              +------------+-------------+
              |                          |
         REST/WS API              EVM RPC (port 3001)
              |                          |
    +---------v----------+    +----------v---------+
    |     HyperCore      |    |      HyperEVM      |
    |  (Order Matching,  |<-->| (EVM-compatible     |
    |   Margin, Funding, |    |  smart contracts,   |
    |   Liquidations)    |    |  Wrapped HYPE,      |
    |                    |    |  CoreWriter bridge)  |
    +--------+-----------+    +----------+----------+
             |                           |
             +----------+  +------------+
                        |  |
               +--------v--v--------+
               |     HyperBFT      |
               | (Custom BFT       |
               |  Consensus)       |
               +--------+----------+
                        |
               +--------v----------+
               |   Bridge2.sol     |
               |  (Arbitrum USDC   |
               |   Bridge)         |
               +-------------------+
```

### Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Consensus** | Custom BFT (HyperBFT) | Sub-second finality for order matching |
| **State Format** | MessagePack (`.rmp`) | Compact binary; faster than JSON, schema-flexible |
| **Compression** | LZ4 | Speed-optimized for real-time block storage |
| **Hashing** | BLAKE3 (state), Keccak256 (signatures) | BLAKE3 for speed, Keccak for EVM compatibility |
| **EVM Engine** | `revm` v19.2 | Rust-native EVM; no CGo overhead |
| **Block Types** | `reth-primitives` v1.1.5 | Leverages Reth's battle-tested block structures |
| **Signing** | EIP-712 + MessagePack action hashing | Type-safe signatures; compact action encoding |
| **Storage** | RocksDB + filesystem | RocksDB for indexed queries; files for sequential data |
| **Network** | Gossip protocol (ports 4001-4002) | Peer discovery + data propagation |

---

## 2. Repository Map

```
hyperliquid-dex/
|
+-- node/                    # Deployment configs, Docker, documentation
|   |                        # NOT source code - closed-source binaries
|   +-- Dockerfile           # Ubuntu 24.04 + hl-visor binary
|   +-- docker-compose.yml   # Node + Pruner services
|   +-- pruner/              # Data retention (48h window)
|   +-- README.md            # Comprehensive operator guide (564 lines)
|
+-- contracts/               # Solidity bridge contract (Arbitrum)
|   +-- Bridge2.sol          # Cross-chain USDC bridge (~830 lines)
|   +-- Signature.sol        # EIP-712 signature utilities
|   +-- tests/               # Rust integration tests
|
+-- hyper-evm-sync/          # EVM state replayer (Rust)
|   +-- src/run.rs           # Block execution engine
|   +-- src/state.rs         # State management + BLAKE3 hashing
|   +-- src/types.rs         # BlockAndReceipts, EvmState structs
|   +-- src/fs.rs            # S3 block downloads + LZ4 decompression
|   +-- src/precompile.rs    # Precompile result replay
|
+-- block-importer/          # RocksDB block indexer (Rust)
|   +-- src/main.rs          # CLI: block files -> RocksDB indexes
|   +-- src/types.rs         # Shared BlockAndReceipts types
|
+-- order_book_server/       # L4/L2 order book WebSocket server (Rust)
|   +-- server/src/          # Order book engine + WS server
|   +-- binaries/            # CLI entry points
|
+-- hyperliquid-rust-sdk/    # Rust trading SDK
|   +-- src/exchange/        # Order placement, cancellation, modification
|   +-- src/info/            # Market data queries
|   +-- src/ws/              # WebSocket subscriptions
|   +-- src/signature/       # EIP-712 signing
|
+-- hyperliquid-python-sdk/  # Python trading SDK
|   +-- hyperliquid/         # exchange.py, info.py, websocket_manager.py
|   +-- examples/            # 43+ example scripts
|
+-- ts-examples/             # TypeScript signing + order examples
+-- hyperliquid-stats/       # FastAPI analytics backend (PostgreSQL)
+-- hyperliquid-stats-web/   # Next.js analytics dashboard
+-- historical_data/         # Sample CSV trade/liquidation data
```

### Lines of Code by Repository

| Repository | Language | Approx. LOC | Purpose |
|------------|----------|-------------|---------|
| `node` | Docker/Markdown/Shell | ~790 | Deployment infrastructure |
| `contracts` | Solidity/Rust | ~2,400 | Bridge contract + tests |
| `hyper-evm-sync` | Rust | ~2,500 | EVM state replay |
| `block-importer` | Rust | ~176 | Block indexing |
| `order_book_server` | Rust | ~5,000 | Order book engine |
| `hyperliquid-rust-sdk` | Rust | ~8,000 | Trading SDK |
| `hyperliquid-python-sdk` | Python | ~3,500 | Trading SDK |
| `hyperliquid-stats` | Python/SQL | ~2,000 | Analytics backend |
| `hyperliquid-stats-web` | TypeScript/React | ~8,000 | Analytics frontend |
| `ts-examples` | TypeScript | ~800 | API examples |

---

## 3. HyperBFT: Consensus Layer

### 3.1 What We Know (from public artifacts)

HyperBFT is Hyperliquid's custom Byzantine Fault Tolerant consensus protocol. While the implementation is closed-source, we can reconstruct its behavior from:

- Node README documentation (validator operations, jailing, delegation)
- Data output formats (consensus logs, replica commands, ABCI states)
- SDK action types (staking, delegation, validator registration)
- Bridge contract validator set management

### 3.2 Consensus Properties

| Property | Value | Source |
|----------|-------|--------|
| **Block Time** | Sub-second | `[INFORMED ASSUMPTION]` from trade latency data |
| **Finality** | Single-slot | Node README: immediate data streaming |
| **Fault Tolerance** | 2/3+ stake-weighted quorum | Bridge2.sol quorum checks |
| **Validator Count** | 24+ mainnet peers | Node README seed peer list |
| **Jailing** | Automatic for poor performance | Node README validator section |
| **Unbonding Period** | 5 minutes | Node README delegation section |
| **Min Self-Delegation** | 10,000 HYPE (10^15 wei) | Node README |

### 3.3 Validator Architecture

```
                   Validator Node
        +-------------------------------+
        |                               |
        |  hl-visor (Process Manager)   |
        |       |                       |
        |       v                       |
        |  hl-node (Consensus Engine)   |
        |       |                       |
        |  +----+----+                  |
        |  |         |                  |
        |  v         v                  |
        | Hot Key   Cold Key            |
        | (Signer)  (Validator/Funds)   |
        |                               |
        | Ports: 4000-4010 (Consensus)  |
        |        4001-4002 (Gossip)     |
        +-------------------------------+
```

**Key Dual-Key Architecture:**
- **Hot wallet** (signer key): Used for block signing, consensus participation. Runs on validator machine.
- **Cold wallet** (validator key): Holds funds, receives delegation rewards. Kept offline.

### 3.4 Data Output Format

The consensus layer writes to a structured filesystem:

```
~/hl/data/
  replica_cmds/{start_time}/{date}/{height}     # Transaction blocks
  periodic_abci_states/{date}/{height}.rmp       # State snapshots (every 10K blocks)
  node_logs/consensus/{date}/{hour}              # Consensus messages
  node_trades/hourly/{date}/{hour}               # Trade events
  node_fills/hourly/{date}/{hour}                # Fill events
  node_order_statuses/hourly/{date}/{hour}       # Order status changes
  node_raw_book_diffs/hourly/{date}/{hour}       # Order book diffs
  visor_child_stderr/{date}/{node_binary_index}  # Crash logs (never pruned)
```

**`[INFORMED ASSUMPTION]`**: The ABCI state format (`.rmp` = MessagePack) and the `translate-abci-state` CLI command suggest an ABCI-like interface between consensus and application layers, similar to Tendermint/CometBFT's Application Blockchain Interface. The naming `abci_states` is a strong signal that either:
1. HyperBFT was forked from Tendermint and the ABCI interface was retained, or
2. The team adopted the ABCI abstraction pattern for clean consensus/application separation.

### 3.5 HyperBFT vs Academic BFT

| Feature | HyperBFT | PBFT | HotStuff | Tendermint |
|---------|----------|------|----------|------------|
| **Message Complexity** | Unknown | O(n^2) | O(n) | O(n^2) |
| **Finality** | Single-slot | Multi-round | 3-phase | 2-phase |
| **Leader Rotation** | Unknown | View-change | Round-robin | Proposer election |
| **Validator Set Changes** | On-chain (Bridge2.sol) | Static | Dynamic | EndBlock |
| **Jailing** | Automatic | N/A | N/A | Evidence-based |
| **Delegation** | Native HYPE token | N/A | N/A | Application-level |

The table values sourced from code (validator set changes, jailing, delegation, quorum, finality) are documented in sections 3.2, 3.3, and 6.2.

**`[INFORMED ASSUMPTION]`**: The following aspects of HyperBFT are inferred, not directly observed in code:
- **Message complexity** — no visibility into validator-to-validator gossip; could be O(n) (HotStuff-like) or O(n^2) (PBFT/Tendermint-like)
- **Leader rotation mechanism** — no evidence of which protocol is used (view-change, round-robin, or reputation-based)
- **Optimistic fast path** — sub-second block times suggest an optimistic path similar to HotStuff's optimistic responsiveness, but the fallback mechanism is unknown
- **Relationship to HotStuff** — the name "HyperBFT" and performance characteristics suggest a HotStuff derivative, but this is unconfirmed

---

## 4. HyperCore: L1 Execution Layer

### 4.1 Architecture Overview

HyperCore is the application layer that processes all trading operations. Its API surface is fully exposed through the SDKs:

```
          +-- HyperCore Application Layer --+
          |                                 |
          |  +---------------------------+  |
          |  | Order Matching Engine     |  |
          |  | - Limit, Market, Trigger  |  |
          |  | - TP/SL (positionTpsl)    |  |
          |  | - TWAP execution          |  |
          |  +---------------------------+  |
          |                                 |
          |  +---------------------------+  |
          |  | Margin Engine             |  |
          |  | - Cross margin            |  |
          |  | - Isolated margin         |  |
          |  | - Portfolio margin        |  |
          |  +---------------------------+  |
          |                                 |
          |  +---------------------------+  |
          |  | Liquidation Engine        |  |
          |  | - Auto-deleverage         |  |
          |  | - HLP vault as backstop   |  |
          |  +---------------------------+  |
          |                                 |
          |  +---------------------------+  |
          |  | Funding Rate Engine       |  |
          |  | - 1-hour intervals        |  |
          |  | - Oracle-based premium    |  |
          |  +---------------------------+  |
          |                                 |
          |  +---------------------------+  |
          |  | Spot Engine               |  |
          |  | - Token registry          |  |
          |  | - Spot/perp bridging      |  |
          |  | - Builder-deployed DEXs   |  |
          |  +---------------------------+  |
          |                                 |
          |  +---------------------------+  |
          |  | Staking & Delegation      |  |
          |  | - HYPE token staking      |  |
          |  | - Validator delegation    |  |
          |  | - Commission system       |  |
          |  +---------------------------+  |
          |                                 |
          +--+---------------------------+--+
             |                           |
        REST/WS API                  ABCI State
        (port 3001)                  (MessagePack)
```

### 4.2 Action Types (Complete Taxonomy)

Extracted from the Rust SDK's `actions.rs` and Python SDK's `exchange.py`:

#### L1 Actions (Signed with MessagePack hash)
```
Order           - Place limit/market/trigger orders
Cancel          - Cancel by OID
CancelByCloid   - Cancel by client order ID
BatchModify     - Modify existing orders
UpdateLeverage  - Change margin/leverage settings
UpdateIsolatedMargin - Add/remove isolated margin
UsdClassTransfer - Move funds between perp/spot
VaultTransfer   - Deposit/withdraw from vault
SetReferrer     - Set referral code
ScheduleCancel  - Time-delayed cancellation
```

#### User-Signed Actions (EIP-712 typed data)
```
UsdTransfer        - Cross-chain USD transfer
SpotTransfer       - Spot token transfer
Withdraw           - Bridge withdrawal
SendAsset          - Inter-DEX asset transfer
TokenDelegate      - Stake/undelegate HYPE
ApproveAgent       - Create API key/agent
ApproveBuilderFee  - Approve builder fee rate
ConvertToMultiSig  - Enable multi-sig account
MultiSigAction     - Execute multi-sig operation
```

#### System/Admin Actions
```
CValidatorRegister    - Register as validator
CValidatorChangeProfile - Update validator info
SpotDeployRegisterToken - Deploy new token
SpotDeployRegisterSpot  - Create spot pair
PerpDeployRegisterAsset - Deploy perp market
```

### 4.3 Signing Architecture

Two signing paradigms optimized for different use cases:

**Paradigm 1: L1 Action Signing (Fast Path)**
```
action_dict
    |
    v
msgpack.packb(action)           # Serialize to MessagePack bytes
    |
    v
bytes + nonce(8 bytes BE)       # Append timestamp nonce
    |
    v
bytes + vault_flag(1 byte)      # 0x00 or 0x01 + vault_address
    |
    v
bytes + expires_flag(optional)  # Optional expiration
    |
    v
keccak256(bytes)                # Hash the payload
    |
    v
EIP-712 sign as "Agent"        # Sign with {source, connectionId}
    |                           # Domain: chainId=1337, name="Exchange"
    v
{r, s, v} signature
```

**Paradigm 2: User-Signed Action (Explicit Types)**
```
action_dict
    |
    v
Add hyperliquidChain + signatureChainId
    |
    v
Construct EIP-712 types + domain
    |
    v
signTypedData(domain, types, action)
    |
    v
{r, s, v} signature
```

**`[INFORMED ASSUMPTION]`**: The dual signing paradigm is a deliberate optimization. L1 actions (orders, cancels) use MessagePack hashing for speed - MessagePack serialization is ~10x faster than JSON and the resulting hash is a single keccak256 call regardless of action complexity. User-signed actions (transfers, staking) use full EIP-712 typed data for transparency and wallet compatibility. This is a classic FAANG pattern: optimize the hot path (order submission), keep the cold path (fund movements) transparent and auditable.

### 4.4 Wire Format Optimization

The SDK reveals an aggressive field-name compression scheme for order data:

```rust
// Wire format uses single-char field names
#[serde(rename = "a", alias = "asset")]     // asset -> a
#[serde(rename = "b", alias = "isBuy")]     // isBuy -> b
#[serde(rename = "p", alias = "limitPx")]   // limitPx -> p
#[serde(rename = "s", alias = "sz")]        // sz -> s
#[serde(rename = "r", alias = "reduceOnly")]// reduceOnly -> r
#[serde(rename = "t", alias = "orderType")] // orderType -> t
#[serde(rename = "c", alias = "cloid")]     // cloid -> c
```

**`[INFORMED ASSUMPTION]`**: This compression reduces MessagePack payload size by ~40-60% for order messages, directly impacting:
1. Network bandwidth on the gossip layer
2. Block size (orders are the dominant transaction type)
3. Signature computation time (smaller payloads = faster keccak256)

This is a common pattern in latency-sensitive systems where serialization overhead compounds at scale.

### 4.5 Numeric Precision

```
Wire decimals: 8 decimal places
Price format: String with trailing zero removal
Storage: Integer representation (price * 10^8)
Side encoding: "A" (Ask) / "B" (Bid) - single char
```

All prices and sizes flow through `float_to_string_for_hashing()` which normalizes to exactly 8 decimal places, then strips trailing zeros. This ensures deterministic hashing regardless of client implementation.

---

## 5. HyperEVM: EVM Execution Environment

### 5.1 Architecture

HyperEVM is an EVM-compatible execution environment that runs alongside HyperCore. The `hyper-evm-sync` repository reveals the complete architecture:

```
     HyperCore (L1 Consensus)
            |
            | ABCI State contains:
            |   exchange.hyper_evm.state2 (EvmState)
            |   exchange.hyper_evm.latest_block2 (EvmBlock)
            |
            v
     +------+-------+
     |  HyperEVM    |
     |              |
     |  Chain IDs:  |
     |  Mainnet=999 |
     |  Testnet=998 |
     |              |
     |  System Contracts:           |
     |  0x2222...2222 (Native HYPE) |
     |  0x5555...5555 (WHYPE ERC20) |
     |  0x3333...3333 (CoreWriter)  |
     +------------------------------+
```

### 5.2 System Contracts

Three system contracts are deployed at genesis (block 1) or at specific heights:

#### Native Token System (`0x2222...2222`)
- Deployed at block 1
- Initial balance: 10^27 units
- Handles native HYPE token receipts (msg.value transfers)
- Emits events on receive: `event(address indexed sender, uint256 value)`

#### Wrapped HYPE / WHYPE (`0x5555...5555`)
- Deployed at block 1
- Full WETH9-compatible ERC20 implementation
- Storage layout: slot 0 = name ("Wrapped HYPE"), slot 1 = symbol ("WHYPE"), slot 2 = decimals (18)
- Standard wrap/unwrap with deposit/withdraw pattern

#### CoreWriter (`0x3333...3333`)
- Deployed at block 7,578,299
- Bridge between HyperEVM and HyperCore
- Accepts calldata and emits events for HyperCore processing
- Pattern: `emit event(address indexed sender, bytes calldata)` after 400 iterations (gas burn for metering)

### 5.3 Block Processing Pipeline

From `hyper-evm-sync/src/run.rs`:

```
For each block:
  1. Deploy system contracts if at deployment block
  2. Process system transactions (precompile calls)
     - Results are pre-computed, not re-executed
     - Recorded in BlockAndReceipts.system_txs
  3. Recover signers for all user transactions (parallelized)
  4. Execute each transaction via revm:
     - Set up block environment (basefee, coinbase, gas limit)
     - Set up tx environment (sender, gas, value, input)
     - Inject precompile handlers for read precompiles
     - Execute and collect state changes
     - Apply mainnet state diff fixes (17 known divergences)
     - Commit state changes to DB
     - Validate receipt matches expected
  5. Insert block hash into block_hashes mapping
  6. Snapshot state if at checkpoint interval
```

### 5.4 State Model

```rust
struct EvmState {
    evm_db: EvmDb,                    // Account/contract state
    block_hashes: Vec<(U256, B256)>,  // blockhash() support
}

enum EvmDb {
    InMemory {
        accounts: Vec<(Address, DbAccount)>,    // address -> account
        contracts: Vec<(B256, Bytecode)>,        // code_hash -> bytecode
    },
}

struct DbAccount {
    info: DbAccountInfo,             // balance, nonce, code_hash
    storage: Vec<(U256, U256)>,      // slot -> value
}
```

### 5.5 State Verification

```rust
struct StateHash {
    accounts_hash: B256,      // BLAKE3(all account infos)
    contracts_hash: B256,     // BLAKE3(all contract bytecodes)
    storage_hash: B256,       // BLAKE3(all storage slots)
    block_hashes_hash: B256,  // BLAKE3(all block hashes)
}
```

BLAKE3 is used instead of Ethereum's MPT/Keccak256 — ~6x faster, and since state hashing is internal-only (no Merkle proof requirements), speed is prioritized over compatibility.

### 5.6 Mainnet State Patches

17 known block/transaction pairs where EVM execution diverged from expected state:

```rust
// Blocks 1,467,569 through 1,531,366
// All related to improper SELFDESTRUCT operations
// Fix: Remove the affected address from state changes
fix_mainnet_state_diff(block_number, tx_index, is_system_tx, &mut changes);
```

**`[INFORMED ASSUMPTION]`**: These are likely bugs in early versions of the EVM implementation where SELFDESTRUCT handling differed from standard Ethereum semantics. The fix is applied retroactively during state replay to maintain consistency with the canonical chain state. This pattern is common in EVM-compatible chains that discover edge-case divergences after mainnet launch.

### 5.7 Precompile System

HyperEVM uses custom precompiles that bridge to HyperCore:

```rust
// Read precompiles: results are pre-computed and replayed
struct ReadPrecompileInput {
    input: Bytes,
    gas_limit: u64,
}

enum ReadPrecompileResult {
    Ok { gas_used: u64, bytes: Bytes },
    OutOfGas,
    Error,
    UnexpectedError,
}
```

**`[INFORMED ASSUMPTION]`**: The precompile replay pattern suggests that HyperEVM precompiles query HyperCore state (e.g., oracle prices, position data, margin information). During state replay, these results are recorded and replayed rather than re-queried, ensuring deterministic execution without requiring a live HyperCore instance.

### 5.8 Block Storage

```
S3 Bucket: hl-mainnet-evm-blocks
Path: {block / 1M}/{block / 1K}/{block}.rmp.lz4

Format: MessagePack -> LZ4 compressed
Contents: Vec<BlockAndReceipts>  (always length 1)
Block Type: reth-primitives::SealedBlock (v1.1.5)
```

---

## 6. Bridge Architecture

### 6.1 Bridge2.sol Design

The bridge operates on Arbitrum and manages USDC transfers:

```
Arbitrum (Bridge2.sol)              Hyperliquid L1
+-------------------+              +-------------------+
|                   |              |                   |
| USDC Pool         |   Deposit    | User Accounts     |
| (ERC20)       ----+--Events----->| (credited)        |
|                   |              |                   |
| Withdrawal Queue  |   Sign       | Validators        |
| (dispute period)  |<--Withdraw---| (hot keys)        |
|                   |              |                   |
| Validator Set     |   Update     | Consensus         |
| (hot/cold keys)   |<--ValSet-----| (epoch changes)   |
|                   |              |                   |
| Emergency Lock    |   Lock/      | Lockers           |
| (locker voting)   |<--Unlock-----| (hot keys)        |
+-------------------+              +-------------------+
```

### 6.2 Security Model

**Four layers of defense:**

1. **Quorum Requirement**: 2/3+ stake-weighted validator signatures for all operations
2. **Dual-Key Separation** (section 3.3): Hot keys for withdrawals/proposals, cold keys for configuration/emergency actions
3. **Dispute Period**: Configurable time + block-based waiting period before withdrawal finalization
4. **Emergency Lock**: Any `lockerThreshold` number of lockers can pause the bridge; unlock requires cold key quorum

### 6.3 Withdrawal Flow

```
1. User initiates withdrawal on L1
2. Validators sign withdrawal with hot keys
3. Anyone calls Bridge2.batchedRequestWithdrawals()
4. Withdrawal enters dispute period
5. During dispute: lockers can vote to freeze bridge
6. After dispute: finalizer calls batchedFinalizeWithdrawals()
7. USDC transferred to user on Arbitrum
```

### 6.4 Validator Set Updates

```
1. L1 consensus produces new validator set (epoch N+1)
2. Current validators (hot keys) sign update
3. Bridge2.updateValidatorSet() called with 2/3+ signatures
4. Update enters dispute period
5. After dispute: Bridge2.finalizeValidatorSetUpdate()
6. New validator set becomes active on Arbitrum
```

---

## 7. Data Pipeline & Analytics

### 7.1 Data Flow

```
HyperCore L1
    |
    v
File System (~/hl/data/)
    |
    +---> replica_cmds (transaction blocks)
    +---> node_trades/fills/order_statuses (streaming data)
    +---> periodic_abci_states (snapshots every 10K blocks)
    |
    v
AWS S3 (compressed archives)
    |
    +---> hyper-evm-sync (EVM state replay)
    +---> block-importer (RocksDB indexing)
    +---> hyperliquid-stats (PostgreSQL ETL)
    |
    v
hyperliquid-stats-web (Next.js dashboard)
```

### 7.2 Order Book Server

The `order_book_server` provides real-time L4 (individual order) and L2 (aggregated level) order book data:

**Architecture:**
```
Node filesystem (file watcher)
    |
    +-- node_order_statuses_by_block/
    +-- node_raw_book_diffs_by_block/
    +-- node_fills_by_block/
    |
    v
OrderBookListener (notify crate)
    |
    v
OrderBookState (BTreeMap<Px, LinkedList<Oid, Order>>)
    |
    v
WebSocket Server (axum + yawc)
    |
    +-- /ws endpoint
    +-- Subscriptions: l2Book, l4Book, trades
    +-- Broadcast channel (Arc<InternalMessage>)
    +-- Per-client filtering
```

**Performance optimizations:**
- Custom slab-backed linked list for O(1) order insertion/removal at each price level
- BTreeMap for O(log n) price level management
- Rayon parallel snapshot generation across coins
- Pre-computed L2 variants (10 per coin) cached by params
- WebSocket compression (flate2) + broadcast channel (single computation, N subscribers)

---

## 8. Code Patterns & Engineering Practices

### 8.1 Naming Conventions

| Context | Convention | Example |
|---------|-----------|---------|
| Rust structs | PascalCase | `OrderBookState`, `BlockAndReceipts` |
| Rust functions | snake_case | `apply_updates`, `process_block` |
| Serde fields | camelCase (API) | `limitPx`, `reduceOnly`, `orderType` |
| Wire format | Single char | `a` (asset), `b` (isBuy), `p` (price) |
| Solidity | mixedCase | `batchedRequestWithdrawals` |
| Python | snake_case | `market_open`, `bulk_orders` |
| Constants | SCREAMING_SNAKE | `MAINNET_CHAIN_ID`, `WIRE_DECIMALS` |

### 8.2 Design Patterns

**1. Dual-SDK Parity**
Both Rust and Python SDKs expose identical API surfaces with language-idiomatic wrappers. This ensures feature parity and reduces cognitive load for developers switching languages.

**2. Builder/Fluent API**
```rust
// Order construction uses typed builders
ClientOrderRequest {
    asset: "ETH",
    is_buy: true,
    limit_px: 3500.0,
    sz: 0.5,
    order_type: ClientOrder::Limit(ClientLimit { tif: "Gtc" }),
    reduce_only: false,
    cloid: Some(Uuid::new_v4()),
}
```

**3. Channel-Based Concurrency**
```rust
// Producer-consumer with bounded channels
let (tx, rx) = mpsc::channel::<Vec<(u64, Vec<PreprocessedBlock>)>>(1);
// Reader task -> channel -> Processor task
```

**4. Trait-Based State Abstraction**
```rust
pub trait State: Database {
    fn inject_contract(&mut self, address: Address, bytecode: Bytes);
    fn insert_storage(&mut self, address: Address, slot: U256, value: U256);
    fn state_hash(&self) -> StateHash;
}
```

**5. Newtype Pattern for Domain Safety**
```rust
pub struct Oid(u64);   // Order ID - cannot accidentally use as Price
pub struct Px(u64);    // Price - cannot accidentally use as Size
pub struct Sz(u64);    // Size - cannot accidentally use as Order ID
pub struct Coin(String); // Coin symbol with spot detection
```

### 8.3 Error Handling

| Repo | Strategy | Rationale |
|------|----------|-----------|
| `hyper-evm-sync` | Panic on failure | Archive replay: fail-fast is correct |
| `order_book_server` | `Result<T>` + graceful degradation | Live service: must stay running |
| `rust-sdk` | `thiserror` enum (25 variants) | Client library: rich error context |
| `python-sdk` | Exception hierarchy | Pythonic: `ClientError`, `ServerError` |
| `contracts` | Solidity `require()` + events | On-chain: revert with reason |

### 8.4 Serialization Strategy

```
Layer 1 (Consensus):   MessagePack (.rmp)     - compact, fast
Layer 2 (Storage):     MessagePack + LZ4      - compressed archival
Layer 3 (API):         JSON                   - human-readable, universal
Layer 4 (Signing):     MessagePack -> Keccak  - deterministic hashing
Layer 5 (State Hash):  BLAKE3                 - fast verification
Layer 6 (RocksDB):     MessagePack keys       - compact indexing
```

### 8.5 Testing Patterns

| Repo | Testing Approach | Coverage Focus |
|------|-----------------|----------------|
| `rust-sdk` | Unit tests with hard-coded expected signatures | Cryptographic correctness |
| `contracts` | Full integration tests (Tendermint + Hardhat) | End-to-end bridge flows |
| `order_book_server` | No visible tests | `[INFORMED ASSUMPTION]` tested via integration |
| `hyper-evm-sync` | Receipt assertion during replay | State consistency verification |
| `block-importer` | No tests | Simple utility, failure = panic |

### 8.6 Performance Optimizations

Detailed in their respective sections:
- Wire format compression (section 4.4)
- Integer arithmetic (section 4.5)
- BLAKE3 state hashing (section 5.5)
- Order book data structures and caching (section 7.2)
- Serialization stack (section 8.4)

---

## 9. Informed Assumptions & Design Rationale

### 9.1 Why Custom Consensus (HyperBFT)?

**`[INFORMED ASSUMPTION]`**: Standard Tendermint/CometBFT would introduce ~1-2 second block times due to its two-phase commit. For a perpetual futures exchange processing thousands of orders per second, this latency is unacceptable. HyperBFT likely implements:

1. **Optimistic fast path**: Single-round consensus when leader is honest (similar to HotStuff's optimistic responsiveness)
2. **Pipelined block production**: Overlapping proposal/voting phases (like Narwhal/Tusk)
3. **Application-aware prioritization**: Order matching likely happens at consensus proposal time, not post-commit

See section 3.5 for the full comparison table and evidence breakdown.

### 9.2 Why Closed-Source Core?

**`[INFORMED ASSUMPTION]`**: The closed-source strategy serves multiple purposes:

1. **MEV Protection**: Open-sourcing the matching engine would expose optimization opportunities for MEV extraction
2. **Competitive Advantage**: The order matching algorithm and margin engine are core IP
3. **Security Through Obscurity** (supplementary): While not a primary defense, it raises the barrier for exploits
4. **Rapid Iteration**: No backward-compatibility commitments to third-party forks

See section 10.3 for the decentralization implications of this choice.

### 9.3 Why Arbitrum for the Bridge?

**`[INFORMED ASSUMPTION]`**: Arbitrum was chosen because:
1. USDC liquidity is concentrated on Arbitrum
2. Lower gas costs than Ethereum L1 for bridge operations
3. `ArbSys` precompile provides accurate block numbers for dispute period calculation
4. Established bridge infrastructure and security audit ecosystem

### 9.4 Why revm + reth-primitives?

**`[INFORMED ASSUMPTION]`**: Instead of building a custom EVM from scratch:
1. `revm` is the most actively maintained Rust EVM implementation
2. `reth-primitives` provides battle-tested block/transaction types
3. Both are used in Reth (Paradigm's Ethereum client), ensuring upstream maintenance
4. Rust-native: no CGo boundary overhead (unlike using go-ethereum's EVM)
5. `revm`'s handler system allows custom precompile injection

### 9.5 Why Filesystem-Based Data Over a Database?

**`[INFORMED ASSUMPTION]`**: The data output format (section 3.4) and pipeline (section 7.1) reveal a filesystem-first approach:
1. **Write performance**: Sequential file writes are faster than database transactions
2. **Pruning simplicity**: `find -mmin +2880 -delete` is simpler than database TTL
3. **Composability**: Files can be consumed by any tool (grep, wc, custom parsers)
4. **Separation of concerns**: The node writes; dedicated tools (block-importer, stats ETL) index and query

### 9.6 Why 10,000 HYPE Minimum and 5-Minute Unbonding?

**`[INFORMED ASSUMPTION]`**: The parameters in section 3.2 reveal a deliberate trade-off:
1. **10,000 HYPE minimum** — Sybil resistance + meaningful economic exposure, without being prohibitively high
2. **5-minute unbonding** — Prioritizes capital efficiency and user experience over long-range attack resistance. Viable because the validator set is small and closely monitored

### 9.7 Architectural Comparison

| Aspect | Hyperliquid | Google Spanner | Meta TAO | Coinbase Exchange |
|--------|-------------|----------------|----------|-------------------|
| **Consensus** | Custom BFT | Paxos + TrueTime | Raft | N/A (centralized) |
| **Serialization** | MessagePack | Protocol Buffers | Thrift | Protocol Buffers |
| **State Storage** | Files + RocksDB | Colossus | MySQL + Memcached | PostgreSQL |
| **Compression** | LZ4 | Snappy | zstd | gzip |
| **Monitoring** | File-based logs | Dapper/Monarch | Scuba | Datadog |

**Key takeaway**: The architecture most closely resembles a traditional HFT system adapted for decentralized consensus, rather than a typical blockchain. This points to a team with quantitative trading systems experience.

---

## 10. Blockchain Trilemma & Decentralization Assessment

**`[INFORMED ASSUMPTION]`**: This entire section is an opinionated assessment based on code evidence. It reflects engineering trade-offs, not value judgments.

### 10.1 The Trilemma Scorecard

| Dimension | Grade | Rationale |
|-----------|-------|-----------|
| **Scalability** | Strong | See sections 4.4, 4.5, 5.4, 8.6 |
| **Security** | Moderate-Strong | See sections 3.3, 6.2 |
| **Decentralization** | Weak | See 10.3 below |

**Hyperliquid clearly prioritizes scalability, then security, then decentralization.** This is a deliberate trade-off, not an oversight.

### 10.2 Scalability & Security Summary

The scalability evidence is detailed in sections 4.4 (wire format), 4.5 (numeric precision), 5.4 (state model), 8.4 (serialization strategy), and 8.6 (performance optimizations). See section 9.7 for the architectural comparison.

The security model is covered in sections 3.3 (validator architecture), 6.2 (bridge security), and 9.2 (closed-source rationale). Key weaknesses:
- **Unauditable core** — the closed-source `hl-node` means users trust the team's implementation of matching, margin, and liquidation
- **No formal verification** — no evidence of formal proofs for consensus safety/liveness (contrast: Tendermint has TLA+ specs)
- **17 mainnet state patches** (section 5.6) — EVM edge-case bugs required retroactive fixes

### 10.3 Decentralization (Weak)

This is where Hyperliquid diverges most from blockchain philosophy.

**Validator set** (section 3.2):
- Small set relative to other chains (see 10.4 spectrum)
- No evidence of permissionless validator joining — the seed peer list suggests a curated set

**Software distribution** (see also 9.2):
- Single closed-source binary, no alternative client implementations (contrast: Ethereum has 5+ clients)
- `hl-visor` auto-updates — validators cede upgrade authority to the team

**State verification:**
- No light client protocol — BLAKE3 hashing (section 5.5) is internal-only, no Merkle proofs for external verification
- `hyper-evm-sync` replays blocks but requires trusted S3 data source
- No fraud proofs or validity proofs

**Governance:**
- No on-chain governance visible in any public repository
- Validator set updates flow through `Bridge2.sol` but are initiated by existing validators (self-referencing trust)
- Token delegation exists but no evidence of governance weight for delegators

**Data availability:**
- Block data stored on AWS S3 — centralized infrastructure dependency
- Local data pruned aggressively (section 9.5), no peer-to-peer archive protocol

### 10.4 Decentralization Spectrum

```
More Decentralized                              Less Decentralized
<-----+----------+----------+----------+----------+----->
      |          |          |          |          |
   Bitcoin    Ethereum   Cosmos Hub  Solana   Hyperliquid
   ~15K nodes  ~900K val  180 val    ~1900    24 validators
   Open src   Open src   Open src   Open src  Closed src
   Full nodes Full nodes Light cli  Full nodes No light cli
   PoW/PoS    PoS        PoS        PoS       PoS
   21 day     27 hr      21 day     ~2 day    5 min unbond
```

### 10.5 The Core Tension

Hyperliquid is architecturally closer to a **federated exchange with on-chain settlement** than a permissionless blockchain:

1. **It trades like a CEX**: The performance optimizations in sections 4.4, 8.4, 8.6 are TradFi exchange design patterns, not blockchain patterns
2. **It settles like a chain**: BFT consensus, validator signatures, deterministic state transitions — the settlement layer has genuine crypto guarantees
3. **It bridges like a multisig**: Bridge2.sol's quorum-of-validators model (section 6.2) is functionally a sophisticated multisig, not a trustless bridge

Users trust that 2/3+ of 24 validators won't collude, rather than trusting a single corporate entity. This is a meaningful improvement over pure CEX custody, but falls short of the permissionless, censorship-resistant properties of Bitcoin or Ethereum.

---

## 11. Revenue Model

**`[INFORMED ASSUMPTION]`**: This section is inferred entirely from code structures. No internal financial data is available.

### 11.1 Revenue Streams Visible in Code

**1. Trading Fees (Primary)**

The fee system is the most explicitly documented revenue mechanism. From `info/sub_structs.rs` and `info.py`:

```
FeeSchedule {
    add: String,            // maker (add liquidity) rate
    cross: String,          // taker (cross spread) rate
    referral_discount: String,
    tiers: {
        mm: [{ add, maker_fraction_cutoff }],   // market maker tiers
        vip: [{ add, cross, ntl_cutoff }],       // volume-based VIP tiers
    }
}
```

Every fill includes a `fee` and `fee_token` field (visible in `UserFillsResponse` and WS `TradeInfo`). The `fee_token` field suggests fees can be denominated in different tokens (likely USDC for perps, the traded token for spot).

The tiered structure (VIP tiers by `ntl_cutoff` = notional volume cutoff, MM tiers by `maker_fraction_cutoff`) follows a standard exchange fee schedule: higher volume = lower fees.

The stats dashboard tracks `total_accrued_fees` as a dedicated time-series — confirming fee collection is a core metric the team monitors.

**2. Spot Token Deployment Auctions (HIP-1)**

From `exchange.py`:
```python
spot_deploy_register_token("TEST0", sz_decimals=2, wei_decimals=8,
                           max_gas=1000000000000, full_name="...")
```

Token deployment uses an **auction mechanism** with `max_gas` denominated in HYPE (10^12 = 1,000 HYPE at 10^9 wei precision). The `query_spot_deploy_auction_status()` endpoint confirms this is a competitive auction, not a fixed fee. Deployers bid HYPE to register new tokens — this is a direct HYPE burn/payment to the protocol.

**3. Perp Market Deployment Auctions**

From `perp_deploy.py`:
```python
perp_deploy_register_asset(dex=DUMMY_DEX, max_gas=1000000000000,
                           coin="test:TEST0", ...)
```

Same auction model as spot — builders pay HYPE to deploy perpetual markets. `query_perp_deploy_auction_status()` provides auction timing and gas information.

**4. Deployer Trading Fee Share**

From `exchange.py`:
```python
spot_deploy_set_deployer_trading_fee_share(token, "100%")
```

Token deployers can claim up to 100% of trading fees generated by their token pair. Default is 100%, can only decrease. This means the protocol takes 0% of spot trading fees by default for deployed tokens — deployers capture all of it. The protocol's cut on deployer-created spot pairs is whatever the deployer doesn't claim.

**5. Builder Fees**

From `builder.rs` and `actions.rs`:
```rust
BuilderInfo { builder: String, fee: u64 }
ApproveBuilderFee { builder: Address, max_fee_rate: String }
```

Third-party builders (frontends, aggregators, bots) can attach fees to orders they route. Users must explicitly `approve_builder_fee` with a `max_fee_rate` (e.g., "0.1%"). This is a fee paid by the user to the builder, not to the protocol — but it creates ecosystem revenue.

**6. HLP Vault (Hyperliquidity Provider)**

From `app.py`:
```python
hlp_addresses = ["0xdfc24b077bc1425ad1dea75bcb6f8158e10df303"]
```

The HLP vault is a protocol-controlled vault that acts as counterparty to liquidations and provides liquidity. The stats dashboard has dedicated endpoints for `hlp_positions`, `hlp_liquidator_pnl`, and `cumulative_hlp_liquidator_pnl`. The vault earns P&L from:
- Taking the other side of liquidated positions
- Market-making activity

This is protocol-owned capital generating trading returns, not a fee — but it's a revenue source.

**7. Liquidation Surplus**

The `liquidated_account_value` vs `liquidated_ntl_pos` fields in the liquidations table suggest the protocol captures the difference between a liquidated position's remaining margin and the liquidation execution price. This surplus flows somewhere — likely to the HLP vault or an insurance fund.

### 11.2 Revenue Streams NOT Visible in Code

- **Bridge fees**: `Bridge2.sol` has no fee mechanism — deposits and withdrawals appear free
- **Gas fees**: No evidence of EVM gas fees accruing to the protocol (typical L1s burn or distribute gas fees, but HyperEVM's fee structure is not visible in public code)
- **Staking commission**: Validator commission rates are not visible in the public codebase. The `delegatorRewards` endpoint returns rewards with a `source` field, but the commission split is opaque
- **Token inflation/emission**: `ClaimRewards` action exists in the SDK, and `delegatorRewards` returns staking rewards, but the emission schedule and source of rewards (inflation vs fee redistribution) is not visible

### 11.3 Revenue Model Summary

| Stream | Mechanism | Recipient | Visibility |
|--------|-----------|-----------|------------|
| **Trading fees** | Maker/taker spread per trade | Protocol | Explicit in SDK |
| **Spot deploy auctions** | HYPE auction for token listing | Protocol (HYPE burn/payment) | Explicit in SDK |
| **Perp deploy auctions** | HYPE auction for market listing | Protocol (HYPE burn/payment) | Explicit in SDK |
| **HLP vault P&L** | Liquidation counterparty + MM | Protocol-owned vault | Tracked in stats |
| **Liquidation surplus** | Margin remainder after liquidation | Unknown (likely HLP/insurance) | Inferred from data |
| **Deployer fee share** | % of spot trading fees | Token deployer (not protocol) | Explicit in SDK |
| **Builder fees** | User-approved fee to order router | Third-party builder | Explicit in SDK |
| **Validator commission** | Cut of staking rewards | Validators | Opaque |
| **Gas/emission** | EVM gas, token inflation | Unknown | Not visible |

---

## Appendix A: API Endpoints

### Exchange API (`POST /exchange`)
Accepts signed actions for all trading operations.

### Info API (`POST /info`)
| Request Type | Description |
|-------------|-------------|
| `meta` | Perpetual market metadata |
| `spotMeta` | Spot market metadata |
| `clearinghouseState` | User positions & margin |
| `spotClearinghouseState` | Spot balances |
| `openOrders` | Active orders |
| `userFills` | Trade fill history |
| `userFunding` | Funding payment history |
| `l2Book` | Order book snapshot |
| `allMids` | All market mid prices |
| `fundingHistory` | Historical funding rates |
| `candleSnapshot` | OHLCV candles |
| `orderStatus` | Single order lookup |
| `referral` | Referral status |
| `delegations` | Staking delegations |
| `validatorL1Votes` | Validator consensus participation |

### WebSocket API (`wss://api.hyperliquid.xyz/ws`)
| Subscription | Data |
|-------------|------|
| `allMids` | Real-time mid prices |
| `l2Book` | Order book updates |
| `trades` | Trade stream |
| `bbo` | Best bid/offer |
| `candle` | OHLCV updates |
| `orderUpdates` | User order status changes |
| `userEvents` | Fills + liquidations |
| `userFills` | Fill details |
| `userFundings` | Funding payments |
| `webData2` | Extended user portfolio |
| `activeAssetCtx` | Market context updates |
| `notification` | User notifications |

### EVM RPC (`http://localhost:3001/evm`)
Standard Ethereum JSON-RPC (eth_getBlockByNumber, etc.)

---

## Appendix B: Key File Paths

```
# Core Infrastructure (closed-source binaries)
~/hl-visor                   # Process manager
~/hl-node                    # Consensus + execution engine (spawned by visor)
~/visor.json                 # Chain configuration {"chain": "Mainnet"|"Testnet"}

# Data Directories (see section 3.4 for full tree)
~/hl/data/                   # All node output

# RocksDB (block-importer output)
~/hl/hyperliquid_data/db_hub/Rpc  # Block/tx index

# EVM Blocks (S3)
s3://hl-mainnet-evm-blocks/{block/1M}/{block/1K}/{block}.rmp.lz4
```

---

*Document generated from reverse-engineering analysis of `hyperliquid-dex/` GitHub repositories. Last updated: 2026-02-19.*
