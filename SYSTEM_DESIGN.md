# System Architecture & Design (C4 Model)

This document outlines the container-level architecture for the YUGIDEX platform, ensuring trustless execution where necessary while maintaining off-chain speed for complex game logic.

## 1. System Context

YUGIDEX operates at the intersection of a Solana memecoin ($SUMMON) and a fully playable card collection game.

```mermaid
C4Context
    title System Context for YUGIDEX

    Person(player, "Player", "Holds $SUMMON, claims decks, and plays battles")
    
    System(yugidex, "YUGIDEX Platform", "Allows users to claim cNFTs and play PvP matches")
    
    System_Ext(solana, "Solana Blockchain", "Maintains token balances, cNFT trees, and custodial wallets")
    System_Ext(helius, "Helius RPC", "Indexes compressed NFTs and token balances")
    System_Ext(switchboard, "Off-chain RNG Generator", "Provides Verifiable Random Functions (VRF)")
    System_Ext(ipfs, "Pinata IPFS", "Hosts immutable card metadata and artwork")

    Rel(player, yugidex, "Interacts with")
    Rel(yugidex, solana, "Mints cNFTs, custodial wallets SOL")
    Rel(yugidex, helius, "Reads wallet state via DAS API")
    Rel(yugidex, switchboard, "Requests randomness for deck shuffles")
    Rel(yugidex, ipfs, "Fetches card metadata")
```

## 2. Container Diagram

The platform is split into high-performance off-chain components and highly secure on-chain primitives.

```mermaid
C4Container
    title Container Diagram for YUGIDEX

    Person(player, "Player", "Uses the web app")

    System_Boundary(yugidex_platform, "YUGIDEX Platform") {
        Container(webapp, "Web Application", "Next.js, React", "Provides the UI for deck building and battling")
        Container(matchmaker, "Matchmaking Server", "Node.js, Socket.IO", "Handles real-time PvP queues and round states")
        Container(indexer, "State Sync Worker", "Node.js", "Listens to Helius Webhooks for balance changes")
        ContainerDb(database, "PostgreSQL Database", "PostgreSQL", "Stores deck names, locked allocations, ELO, and XP")
    }

    System_Boundary(onchain, "Solana L1") {
        Container(bubblegum, "Metaplex Bubblegum", "Program", "Manages the cNFT Merkle Tree")
        Container(custodial_wallet, "YUGIDEX Custodial Wallet", "Node.js (Backend)", "Holds 0.01 SOL entry fees and handles payouts")
        Container(vrf, "Secure Off-chain RNG", "Program", "Generates trusted entropy")
    }

    Rel(player, webapp, "Uses", "HTTPS/WSS")
    Rel(webapp, matchmaker, "Connects for battles", "WebSocket")
    Rel(webapp, database, "Reads/Writes allocations", "REST/PostgREST")
    
    Rel(matchmaker, vrf, "Requests seed", "RPC")
    Rel(matchmaker, custodial_wallet, "Verifies entry fee payment", "RPC")
    Rel(matchmaker, database, "Updates ELO/XP", "SQL")
    
    Rel(indexer, database, "Updates sell-out deficits", "SQL")
```

## 3. Component Details

### 3.1. Web Application
- **Role**: The main interface for users to connect Phantom/Backpack, view their cNFTs, drag-and-drop cards into 40-card decks, and trigger battles.
- **Technology**: Next.js (App Router), TailwindCSS, Solana Wallet Adapter.

### 3.2. Matchmaking Server
- **Role**: Highly concurrent state machine. Pairs players based on ELO (±150 range, expanding every 10s). Manages the 30-second round timers and matchup resolution.
- **Technology**: Node.js, Socket.IO, Redis (for queue management).

### 3.3. State Sync Worker (Sell-out Reconciliation)
- **Role**: Subscribes to Helius Enhanced Webhooks. If a user's `$SUMMON` balance drops below their locked threshold, this worker flags the user's account in PostgreSQL as `deficit_active = true`, immediately blocking matchmaking access until resolved.

### 3.4. YUGIDEX Custodial Wallet (Backend)
- **Role**: Holds the 0.01 SOL entry fee from both players before a Ranked match begins. After the matchmaker resolves the game, it securely routes 0.018 SOL to the winner and 0.002 SOL to the Millennium Pool.
