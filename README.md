# AMM DEX

A protocol-first Automated Market Maker (AMM) decentralized exchange.

This project implements a **true decentralized exchange (DEX)** based on smart contracts, with a strict separation between on-chain execution, off-chain infrastructure, and frontend interaction.

> This is not a website project.  
> This is a protocol.

---

## 1. Design Goals

The core goals of this DEX are:

- Assets are **always held on-chain**
- Pricing and settlement are **fully determined by smart contracts**
- No off-chain system has authority over trades or balances
- Frontend and backend are fully replaceable
- Protocol logic is minimal, explicit, and auditable

Trust is derived from **code and mathematics**, not from operators.

---

## 2. Architecture Overview

The system follows a strict **three-layer architecture**:


### Core Principle

- **On-chain protocol is the only authority**
- **Off-chain infrastructure is read-only**
- **Frontend only expresses user intent**

---

## 3. On-chain Protocol

The protocol follows a classical **AMM model** using constant-product pricing:


### Components

#### Factory
- Creates and registers trading pairs
- Ensures uniqueness of token pairs
- Does not participate in pricing or swaps

#### Pair (Liquidity Pool)
- Holds reserves of two tokens
- Implements swap, mint, and burn logic
- Enforces the AMM invariant
- Issues LP tokens

#### Router
- Provides user-friendly interfaces
- Supports multi-hop swaps
- Handles slippage protection and deadlines
- Does not store assets or state

Once deployed, protocol contracts are intended to be **immutable**.

---

## 4. Off-chain Infrastructure (Go)

The off-chain layer is an **infrastructure component**, not a business backend.

### Responsibilities

- Listen to on-chain events (Swap, Mint, Burn)
- Index historical data
- Provide fast query APIs
- Compute derived metrics (TVL, volume, APR)

### Explicit Non-Responsibilities

- ❌ Initiating transactions
- ❌ Signing on behalf of users
- ❌ Modifying on-chain state
- ❌ Deciding prices or trade outcomes

> Off-chain systems observe the protocol; they never control it.

---

## 5. Frontend DApp

The frontend is a pure **Web3 decentralized application**.

- Wallet-based authentication
- Direct interaction with Router contracts
- Data fetched from chain or off-chain indexer
- No custody of assets or private keys

The frontend can be freely replaced or forked without affecting the protocol.

---

## 6. Technology Stack

### Smart Contracts
- Solidity ^0.8.x
- Foundry
- OpenZeppelin libraries

### Off-chain Infrastructure
- Go
- go-ethereum
- PostgreSQL
- Redis

### Frontend
- Next.js (React)
- wagmi
- viem

---

## 7. Repository Structure


---

## 8. Security & Immutability

- All asset logic exists exclusively on-chain
- Off-chain failures do not affect asset safety
- Contract bugs are irreversible once deployed
- Extensive testing and auditing are required before deployment

> Bugs are permanent.  
> Rules are irreversible.

---

## 9. Design Philosophy

- Protocol over product
- Mathematics over trust
- Simplicity over feature richness
- Explicit boundaries over convenience

---

## 10. License

MIT License (or to be specified)

---

## Final Note

> A decentralized exchange is not defined by its UI or backend,  
> but by whether anyone can secretly change the rules.

This project is built on the assumption that **no one should be able to**.
