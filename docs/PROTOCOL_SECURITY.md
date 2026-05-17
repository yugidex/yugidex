# Protocol Security & Threat Model

This document outlines the security architecture, potential threat vectors, and mitigations for the YUGIDEX protocol. It follows DevSecOps principles and covers both the off-chain game engine and the on-chain Solana primitives.

## 1. System Trust Boundaries

YUGIDEX spans three primary environments:
1. **Client (Browser/Wallet)**: Untrusted. Can modify local memory, intercept WebSocket traffic, and forge API requests.
2. **Middleware (Matchmaker/DB)**: Semi-trusted. Handles game logic and ELO tracking. Vulnerable to SSRF, IDOR, and injection.
3. **On-Chain (cNFT Tree)**: Trusted. Implements immutable custodial wallet logic and asset ownership.

## 2. Threat Analysis & Mitigations

### 2.1. Sell-out Deficit Evasion (State Desync)
**Threat**: A user claims a Pharaoh deck (locking 2% supply), instantly sells their `$SUMMON` on a DEX, and immediately queues for a Ranked match before the database registers the balance drop.
**Mitigation**: 
- **Real-time verification**: The Matchmaking server queries the Helius DAS API synchronously when the user clicks "Enter Queue". 
- **Helius Webhooks**: Background workers actively listen to SPL token transfers for the `$SUMMON` mint. Any drop below the required lock threshold flips `deficit_active = true` in PostgreSQL, severing the WebSocket connection.

### 2.2. Custodial Wallet Drain
**Threat**: A malicious user calls `resolve_match` directly on the Custodial backend to declare themselves the winner and drain the 0.02 SOL pot.
**Mitigation**:
- The `resolve_match` instruction in `yugidex_custodial wallet` strictly requires the signature of the `authority` keypair (the matchmaker backend). 
- Players cannot invoke resolution themselves. The backend only signs the transaction after validating the deterministic 3-round outcome based on the Secure Off-chain RNG seed.

### 2.3. IDOR on Deck Building
**Threat**: User A sends a POST request to `/api/decks/update` modifying the `deck_id` belonging to User B, injecting cards they do not own.
**Mitigation**:
- Strict Authorization check: The API mandates a signed message from the Solana wallet.
- The middleware queries the Bubblegum Merkle tree to verify that the `wallet_address` actively owns the specific `asset_id` of the cNFT being added to the deck. 

### 2.4. RNG Manipulation
**Threat**: A user predicts the deck shuffle order to guarantee an Exodia starting hand.
**Mitigation**:
- The shuffle seed is never generated client-side or on the Node.js backend. 
- It relies entirely on **Secure Off-chain RNG** (Verifiable Random Function) on Solana. The RNG seed is verified on-chain, and the resulting seed is read by the matchmaking server to deterministically shuffle the 40-card array.

## 3. DevSecOps Integration

### 3.1. CI/CD Security Pipeline
- **SAST**: Semgrep scanning on the Node.js backend to catch generic injection or authorization bypasses.
- **Dependency Scanning**: NPM audit and Dependabot enforced on all PRs.
- **Backend Tests**: Local validator integration tests (`jest`) cover all custodial wallet edge cases (invalid signers, double-resolutions).

### 3.2. Wallet Security (Client)
- No auto-approvals.
- Entry fees (0.01 SOL) are deposited into uniquely seeded PDA custodial wallets (`[b"custodial wallet", player.key]`) rather than a global vulnerable pool.

## 4. Operational Incident Response
If the matchmaking server is compromised, the blast radius is contained. The server cannot drain user wallets; it only has authority over the active match custodial wallets. The maximum loss is limited to the active concurrent games. A kill-switch is implemented to pause `resolve_match` via a multisig upgrade authority if anomalous payout patterns are detected.
