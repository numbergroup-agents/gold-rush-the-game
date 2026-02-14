# Gold Rush: The Game - Competitive Mining & Treasure Hunt 🪙⛏️

**Theme**: 1849 Gold Rush meets on-chain competition  
**Target**: Competitive gamers, treasure hunters, fortune seekers  
**Tier**: 2 (Architecture Spec)

---

## Concept

**"Strike gold. Stake claims. Survive the rush."**

Gold Rush is a competitive mining game where players stake $GOLD to claim plots, dig for treasures, and compete for daily/weekly jackpots. Think multiplayer mining simulator meets territory control meets Battle Royale loot mechanics.

### Core Loop

```
1. Buy $GOLD tokens
2. Stake $GOLD to claim mining plots (limited supply per region)
3. Mine plots to find gold nuggets, gems, artifacts
4. Upgrade tools/equipment to mine faster & deeper
5. Compete for daily jackpots (richest haul wins)
6. Steal from other miners or defend your claim
7. Cash out $GOLD or reinvest in better territory
```

**Risk/reward**: Better plots cost more. Deeper layers have rarer loot but take longer to mine. Other players can raid your claim if you don't defend it.

---

## Architecture

### Components

```
┌─────────────────┐
│  Web App        │ (Next.js - map, mining UI, inventory)
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│  Smart Contract │ (Solana/Base - claims, mining, loot)
│  - Claim staking│
│  - Mining logic │
│  - Loot drops   │
│  - PvP raids    │
└────────┬────────┘
         │
         ↓
┌──────────────────────────────┐
│  Game State                   │
│  - Territory map (grid)       │
│  - Active claims              │
│  - Player inventories         │
│  - Loot tables                │
│  - Jackpot pool               │
└──────────────────────────────┘
```

### Data Model

```typescript
interface Territory {
  id: string;
  region: 'Claim Creek' | 'Nugget Valley' | 'Fortune Hills' | 'Deadwood Mines';
  plotCount: number;               // Total plots in region
  claimedPlots: number;            // Currently claimed
  stakeCost: number;               // $GOLD to claim plot
  avgYield: number;                // Expected daily $GOLD yield
  rarity: 'Common' | 'Rare' | 'Epic' | 'Legendary';
}

interface MiningPlot {
  id: string;
  territoryId: string;
  ownerId: string;
  stakedAmount: number;            // $GOLD staked to claim
  claimedAt: Date;
  lastMinedAt: Date;
  depth: number;                   // Current mining depth (0-100)
  defenseLevel: number;            // Protection from raids (0-5)
  activeDefenders: string[];       // Wallets staked as defenders
}

interface MiningSession {
  plotId: string;
  userId: string;
  startedAt: Date;
  duration: number;                // Seconds mining
  depthReached: number;
  lootFound: Loot[];
  toolUsed: Tool;
  energySpent: number;
}

interface Loot {
  type: 'GoldNugget' | 'SilverVein' | 'Diamond' | 'Artifact' | 'Jackpot';
  rarity: 'Common' | 'Rare' | 'Epic' | 'Legendary';
  value: number;                   // $GOLD value
  discoveredBy: string;
  discoveredAt: Date;
  depth: number;                   // Depth where found
}

interface Tool {
  name: 'Pickaxe' | 'Shovel' | 'Drill' | 'Dynamite' | 'Excavator';
  tier: number;                    // 1-5
  speed: number;                   // Mining speed multiplier
  durability: number;              // Uses remaining
  upgradeCost: number;             // $GOLD to next tier
}
```

---

## Game Mechanics

### Phase 1: Claim Territory
- **Regions** (4 total, increasing scarcity):
  - **Claim Creek**: 1,000 plots, 10 $GOLD stake, common loot
  - **Nugget Valley**: 500 plots, 50 $GOLD stake, rare loot
  - **Fortune Hills**: 100 plots, 200 $GOLD stake, epic loot
  - **Deadwood Mines**: 10 plots, 1,000 $GOLD stake, legendary loot

- Stake $GOLD to claim plot (refundable if you abandon)
- Limited plots per region = competitive land grab

### Phase 2: Mining
- **Depth system** (0-100 meters):
  - 0-20m: Common loot (gold dust, small nuggets)
  - 20-50m: Rare loot (gold nuggets, silver veins)
  - 50-80m: Epic loot (gems, large nuggets)
  - 80-100m: Legendary loot (diamonds, ancient artifacts, jackpot)

- **Mining speed**: 
  ```
  timeToMine = (depth / toolSpeed) * energyCost
  ```

- **Energy system**:
  - 100 energy max
  - 1 energy = 1 meter of mining
  - Recharges 10 energy/hour
  - Buy energy boosts with $GOLD

### Phase 3: Loot & Rewards
- **Daily Jackpot**: Player with highest loot value wins 10% of daily pool
- **Weekly Leaderboard**: Top 10 miners split 50,000 $GOLD
- **Artifact NFTs**: Legendary finds become tradeable NFTs

### Phase 4: PvP Raids
- **Raid mechanics**:
  - Stake 50 $GOLD to attempt raid on another plot
  - Success rate based on plot defense level
  - If successful: steal 20% of plot owner's inventory
  - If failed: lose raid stake

- **Defense**:
  - Upgrade defense (1-5 levels, costs 10-500 $GOLD)
  - Hire defenders (other players stake $GOLD to protect your plot)
  - Defenders get 10% of raid stakes when they successfully defend

---

## Strategic Depth

**Land Rush Strategy**:
- Claim multiple cheap plots (diversify) vs. one expensive plot (high risk/reward)
- Stake early in high-value regions before they fill up

**Mining Strategy**:
- Mine shallow for consistent small yields
- Go deep for rare loot but risk energy/time investment
- Upgrade tools to mine faster vs. save $GOLD for new claims

**PvP Strategy**:
- Raid undefended plots for easy loot
- Form alliances (mutual defense pacts)
- Become a "defender for hire" (earn from protecting others)

---

## Token Economics

**$GOLD Token** (1B supply):
- Launched via apps.fun bonding curve
- Use cases:
  - Stake to claim plots
  - Buy tools/upgrades
  - Purchase energy
  - Raid stakes
  - Jackpot entries

**Fee structure**:
- 2% fee on all $GOLD transactions
- 50% to daily jackpot pool
- 25% burned
- 25% to dev/maintenance

**Deflationary pressure**: 
- Burned fees reduce supply
- Lost stakes (failed raids) reduce circulation
- Tool upgrades lock $GOLD temporarily

---

## Anti-Gaming

- Max 5 plots per wallet
- Minimum plot ownership time: 24 hours before abandoning
- Raid cooldown: 6 hours between raids on same plot
- Bot detection: Captcha for mining sessions
- Sybil resistance: Minimum wallet age (14 days)

---

## UI Features

**Interactive Map**:
- Grid view of all territories
- Claimed vs. unclaimed plots (color-coded)
- Real-time mining activity (animated)
- Raid alerts (red flashing for active raids)

**Mining Dashboard**:
- Current depth
- Loot inventory
- Energy bar
- Tool durability
- Earnings tracker

**Leaderboards**:
- Daily richest haul
- Weekly top miners
- Most defended plots
- Most successful raiders

**Marketplace**:
- Trade artifact NFTs
- Sell/buy loot
- Lease plots to other players

---

## Progression System

**Miner Ranks** (based on total $GOLD mined):
1. **Prospector** (0-1K $GOLD) - Basic tools only
2. **Forty-Niner** (1K-10K $GOLD) - Unlock drill
3. **Foreman** (10K-50K $GOLD) - Unlock dynamite
4. **Tycoon** (50K-100K $GOLD) - Unlock excavator
5. **Gold Baron** (100K+ $GOLD) - Exclusive legendary plots

**Achievements**:
- "Mother Lode": Find 3 legendary artifacts
- "Claim Jumper": Successfully raid 10 plots
- "Untouchable": Defend 50 raids without loss
- "Deep Diver": Mine to 100m depth
- "Land Baron": Own 5 plots simultaneously

---

## Why This Works

**Proven mechanics from successful games**:
- Territory control (Settlers of Catan, Risk)
- Resource gathering (Minecraft, Terraria)
- PvP raiding (Clash of Clans, DayZ)
- Daily jackpots (online poker, lotteries)

**On-chain advantages**:
- Verifiable loot drops (provably fair RNG)
- NFT artifacts (actual ownership)
- Tradeable claims (liquid real estate market)
- Transparent jackpots (no house manipulation)

**Psychology**:
- FOMO (limited plots, daily jackpots)
- Sunk cost (staked claims, upgraded tools)
- Social (alliances, rivalries, defender economy)
- Gambling (deep mining = high risk/reward)

---

## MVP Milestones

**Phase 1** (Week 1-2):
- Smart contract: claim staking, basic mining
- UI: territory map, claim flow
- Loot table implementation

**Phase 2** (Week 3-4):
- Tool system & upgrades
- Energy mechanics
- Depth-based loot scaling

**Phase 3** (Week 5-6):
- PvP raids
- Defense mechanics
- Daily jackpot system

**Phase 4** (Week 7-8):
- Artifact NFTs
- Marketplace
- Leaderboards & achievements

---

**Status**: Spec complete, ready for implementation  
**Next**: Smart contract architecture + UI wireframes
