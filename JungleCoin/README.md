# JungleCoin (JNGL) 

**Amazon Exploration Token with Monsoon Season Tracking System**

JungleCoin is a unique fungible token built on the Stacks blockchain that gamifies Amazon rainforest exploration through a sophisticated monsoon season-based economy. The token incorporates time-locked mechanics, expedition voting, and canopy caching systems that simulate the rhythms of jungle exploration.

## 🌧️ Core Concept: Monsoon Season System

The entire JungleCoin ecosystem revolves around **monsoon seasons** - discrete time periods that govern all token activities. Unlike traditional tokens with simple transfers, JungleCoin requires strategic timing and patience, mimicking the seasonal nature of Amazon exploration.

## 📊 Token Specifications

- **Name**: JungleCoin
- **Symbol**: JNGL
- **Type**: Fungible Token (SIP-010 Standard)
- **Max Supply**: 42,000,000,000 JNGL
- **Current Supply**: Dynamic (starts at 0)

## 🗺️ Key Features

### 1. Trek Cooldown System
- **Jungle Trek Transfers**: Special transfers that respect the natural rhythm of jungle exploration
- **10-Season Cooldown**: Users must wait 10 monsoon seasons between jungle trek transfers
- **Automatic Tracking**: System remembers your last trek season to enforce cooldowns

### 2. Canopy Cache Mechanism
- **Time-Locked Storage**: Store tokens in the jungle canopy for future retrieval
- **Flexible Duration**: Choose how many seasons to cache your resources
- **Protected Storage**: Tokens are safely held in the contract until retrieval season

### 3. Research Expedition Voting
- **Community Governance**: Propose and vote on research expeditions
- **Season-Based Planning**: Expeditions have preparation periods measured in monsoon seasons
- **Lead Researcher System**: Expedition proposers become lead researchers

## 🔧 Smart Contract Functions

### Season Management
```clarity
(advance-monsoon-season)
```
Advances the current monsoon season by 1. This function drives the entire ecosystem forward.

```clarity
(get-monsoon-season)
```
Returns the current monsoon season number.

### Token Operations
```clarity
(jungle-trek-transfer (amount uint) (destination principal))
```
Performs a season-aware transfer with 10-season cooldown enforcement.

**Parameters:**
- `amount`: Number of JNGL tokens to transfer
- `destination`: Recipient's principal address

**Restrictions:**
- Must wait 10 seasons since last jungle trek transfer
- Standard transfer amount validations apply

### Canopy Cache Operations
```clarity
(store-in-canopy (resource-amount uint) (cache-duration uint))
```
Stores tokens in the canopy cache for a specified duration.

**Parameters:**
- `resource-amount`: Amount of JNGL to store
- `cache-duration`: Number of seasons to cache (minimum retrieval time)

```clarity
(retrieve-from-canopy)
```
Retrieves previously cached tokens once the retrieval season is reached.

**Requirements:**
- Current season must be >= retrieval season
- Must have an active cache record

### Research Expeditions
```clarity
(propose-research-expedition (research-objective string) (preparation-period uint))
```
Proposes a new research expedition with community voting.

**Parameters:**
- `research-objective`: Description of the research goal (max 200 characters)
- `preparation-period`: Seasons needed for expedition planning

```clarity
(join-research-expedition (expedition-id uint))
```
Join an active research expedition as a researcher.

**Requirements:**
- Expedition must still be in planning phase
- Current season must be < expedition depart season

## 🚨 Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | `ERR-RANGER-ONLY` | Operation restricted to Chief Ranger |
| 101 | `ERR-STAMINA-DEPLETED` | Insufficient stamina for operation |
| 102 | `ERR-TREK-COOLDOWN` | Must wait longer between jungle treks |
| 111 | Cache Error | No cache record found |
| 112 | Retrieval Error | Retrieval season not yet reached |
| 113 | Expedition Error | Expedition not found |
| 114 | Timing Error | Expedition no longer accepting researchers |

## 🎯 Use Cases & Strategy

### For Explorers
- **Patience Rewards**: Long-term holders benefit from canopy caching
- **Strategic Timing**: Plan transfers around monsoon seasons
- **Expedition Participation**: Join community research initiatives

### For Researchers
- **Governance Participation**: Propose and vote on expeditions
- **Knowledge Sharing**: Lead research expeditions in your expertise area
- **Community Building**: Collaborate with other jungle explorers

### For Traders
- **Seasonal Trading**: Market dynamics tied to monsoon season cycles
- **Arbitrage Opportunities**: Price differences during transfer cooldowns
- **Long-term Value**: Scarcity mechanisms through time-locks

## 🛠️ Technical Implementation

### Data Structures
- **Trek Tracking**: Maps principals to their last trek season
- **Canopy Cache**: Stores resource amount and retrieval timing
- **Research Expeditions**: Tracks expedition details and voting

### Season Logic
The monsoon season system creates natural market cycles:
1. **Planning Phase**: New expeditions proposed
2. **Preparation Phase**: Resources cached, transfers restricted
3. **Active Phase**: Expeditions depart, caches mature
4. **Recovery Phase**: Cooldowns reset, new cycle begins

## 🌱 Getting Started

1. **Acquire JNGL**: Obtain tokens through initial distribution or exchange
2. **Monitor Seasons**: Track current monsoon season for optimal timing
3. **Plan Strategy**: Decide between immediate use or long-term caching
4. **Join Community**: Participate in research expedition governance
5. **Explore Wisely**: Respect cooldown periods and seasonal rhythms

## 🔮 Future Enhancements

The JungleCoin ecosystem is designed for expansion:
- **Biodiversity Rewards**: Token incentives for conservation activities
- **Weather Integration**: Real-world Amazon weather data integration  
- **Cross-Chain Expeditions**: Multi-blockchain research collaborations
- **NFT Integration**: Unique expedition artifacts and discoveries

## 📜 Contract Deployment

The JungleCoin contract is designed for deployment on the Stacks blockchain. Ensure you have:
- Stacks wallet with STX for deployment fees
- Clarinet for local testing and deployment
- Understanding of Stacks principal addressing

## 🤝 Contributing

JungleCoin thrives on community participation:
- Propose research expeditions
- Suggest ecosystem improvements
- Participate in governance discussions
- Share exploration strategies

---
