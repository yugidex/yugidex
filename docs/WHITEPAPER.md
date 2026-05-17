# YUGIDEX Protocol Whitepaper

The incentive structure of on-chain gaming is broken.

Tokens launch. Charts pump. Participants stare at candles until the momentum breaks. Once the speculative velocity stalls, the game ends. The token serves no purpose other than as a vehicle for exit liquidity.

YUGIDEX abandons this model.

We have constructed a closed-loop economy where the token functions as a cryptographic voucher. The asset does not merely represent a share of a network. It is the key to entering the arena.

## The Voucher Mechanic

You hold `$SUMMON`. That is the only requirement.

In a traditional model, you burn your token to acquire a digital asset. The liquidity leaves your wallet. The secondary market decides if you made a mistake.

YUGIDEX uses supply locks instead of supply burns. 

Your `$SUMMON` balance acts as spending power. When you claim a deck pack, a percentage of your supply is cryptographically locked off-chain. The tokens remain in your Solana wallet. You maintain total liquidity. You can sell at any time.

But choices have consequences.

If your balance falls below the required threshold for your claimed decks, the protocol revokes your access to the arena. You cannot claim new decks. You cannot queue for battle. The deficit must be cleared. You either buy back the missing `$SUMMON` or you permanently burn the compressed NFTs from your collection to lower your lock requirement.

Incentives align. The holder chooses between liquidity and progression. 

## The Compressed Collection

Minting a thousand cards on standard SPL tokens is financial suicide.

We use Metaplex Bubblegum. By storing the state in a single Merkle tree with a 1,048,576 leaf capacity, the cost per mint drops to fractions of a cent. The metadata lives immutably on Pinata IPFS. The NFTs remain fully tradeable on Tensor and Magic Eden.

Every deck claim yields exactly 40 random cards. The tier of the deck determines the probability distribution.

A Basic claim locks 0.1% of the supply and yields a 0.1% chance at a Legendary card. A Pharaoh claim locks 2.0% of the supply, guarantees one Egyptian God, and drastically increases the drop rates for Ultra Rares. 

Players calculate their own risk. Maximize quantity to build diverse archetypes, or lock premium supply to hunt the highest tier assets. 

## The Arena

The battle engine runs off-chain for speed. The stakes run on-chain for trust.

A player must hold at least 0.1% `$SUMMON` to enter the queue. Every deck brought into battle must contain exactly 40 cards. 

We built three modes.

**Practice Mode**: Player versus Environment. Test your synergy against algorithmic bots. Earn experience. Risk nothing.
**Ranked Mode**: Player versus Player. The entry fee is 0.01 SOL. Matchmaking relies on a dynamic ELO system. Secure Off-chain RNG provides the cryptographic seed to shuffle the decks deterministically. It is a best-of-three duel. The winner takes 0.018 SOL.
**Wager Mode**: Scheduled for the second protocol upgrade. Stake your actual cards via Bubblegum transfer instructions. The winner takes the opponent's wagered NFT. 

## The Millennium Economy

The protocol funds itself. 

A 10% fee taken from every ranked match flows directly into the Millennium Pool. This pool subsidizes the Secure Off-chain RNG infrastructure. It funds the weekly SOL prizes for the top 10 players on the ELO leaderboard. It powers the seasonal airdrops allocated pro-rata to Pharaoh-tier wallets.

The economy sustains the players. The players sustain the token.

## Conclusion

We built YUGIDEX to end the era of single-use speculative tokens. 

Hold the token. Claim the cards. Enter the arena. 
The meta shifts now.
