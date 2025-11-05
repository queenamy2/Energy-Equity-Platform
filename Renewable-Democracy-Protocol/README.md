# Renewable Energy Investment DAO Smart Contract

A decentralized autonomous organization (DAO) enabling fractional investment in renewable energy infrastructure. This smart contract allows investors to acquire ownership shares in solar, wind, hydro, and biomass projects, receive proportional revenue distributions, and participate in community governance.

## Overview

This smart contract provides a transparent and democratic platform for investing in renewable energy projects. Investors can purchase fractional shares in various energy assets, claim revenue generated from energy production, and vote on governance proposals affecting asset management and operations.

## Key Features

- **Fractional Ownership**: Tokenized shares allow investors to own portions of renewable energy projects
- **Automated Revenue Distribution**: Proportional earnings based on share holdings
- **Democratic Governance**: Voting rights based on stake with configurable quorum and approval thresholds
- **Performance Tracking**: Transparent metrics for energy production and operational efficiency
- **Environmental Impact**: Carbon offset tracking and sustainability metrics
- **Geographic Asset Tracking**: Location data for physical infrastructure
- **Multi-Asset Portfolio Management**: Support for multiple renewable energy projects

## Supported Energy Types

- Solar
- Wind
- Hydro
- Biomass

## Smart Contract Architecture

### Core Data Structures

**Energy Asset Registry**
Stores comprehensive project metadata including:
- Project name and energy type
- Share supply and pricing
- Revenue accumulation and distribution
- Operational status
- Geographic coordinates
- Creation and update timestamps

**Shareholder Portfolio**
Tracks investor positions with:
- Share holdings per asset
- Claimed revenue history
- Last claim block height
- Voting weight

**Performance Metrics**
Monitors asset operations:
- Energy generated
- Operating hours
- Maintenance costs
- Efficiency ratings
- Carbon offset calculations
- Return on investment (ROI)

**Governance Rules**
Configurable parameters for each asset:
- Quorum percentage requirements
- Voting period duration
- Approval threshold
- Timelock period for proposal execution

**Proposal Registry**
Governance proposal tracking:
- Proposer identity
- Proposal category and description
- Funding requests
- Vote tallies (for/against)
- Status and deadlines
- Quorum achievement

## Configuration Constants

- **Minimum Project Value**: 1,000,000 microSTX
- **Voting Power Precision**: 1,000,000 (for percentage calculations)
- **Proposal Approval Requirement**: 75%
- **Maintenance Review Interval**: 144 blocks
- **Maximum Asset Count**: 1,000,000

## Public Functions

### register-energy-project

Registers a new renewable energy project on the platform.

**Parameters:**
- `name`: Project name (max 50 characters)
- `energy-type`: Type of energy (solar/wind/hydro/biomass)
- `share-supply`: Total number of shares to issue
- `share-price`: Price per share in microSTX
- `lat`: Latitude coordinate (integer)
- `lon`: Longitude coordinate (integer)

**Returns:** Asset ID of the newly registered project

**Validations:**
- Name must be non-empty and within character limits
- Energy type must be supported
- Share supply and price must be greater than zero
- Total project value must meet minimum threshold

### purchase-shares

Allows investors to acquire shares in an active energy asset.

**Parameters:**
- `asset-id`: Identifier of the target asset
- `share-quantity`: Number of shares to purchase

**Returns:** Success boolean

**Requirements:**
- Asset must exist and be in "active" status
- Sufficient shares must be available
- Investor must transfer payment (share-quantity × share-price)
- Share quantity must be greater than zero

**Effects:**
- Transfers STX from investor to contract
- Updates available share count
- Records shareholder position with voting weight
- Updates asset registry timestamp

### distribute-revenue

Allocates revenue from energy production to an asset's shareholder pool. Administrator-only function.

**Parameters:**
- `asset-id`: Target asset identifier
- `revenue-amount`: Amount to distribute in microSTX

**Returns:** Success boolean

**Requirements:**
- Must be called by contract owner
- Asset must exist
- Revenue amount must be greater than zero

**Effects:**
- Transfers revenue to contract
- Updates accumulated revenue
- Calculates new revenue per share
- Updates asset timestamp

### create-proposal

Submits a governance proposal for community voting.

**Parameters:**
- `asset-id`: Asset affected by proposal
- `category`: Proposal category (max 20 characters)
- `description`: Detailed description (max 500 characters)
- `funding-request`: Amount of funding requested (0 or positive)

**Returns:** Proposal ID

**Requirements:**
- Proposer must hold shares with minimum 5% voting power
- Asset must exist
- Category and description must be valid
- Funding request must be non-negative

**Effects:**
- Creates proposal record
- Sets voting period based on governance rules
- Initializes vote tallies at zero
- Sets status to "active"

## Read-Only Functions

### get-asset-details

Retrieves complete information about a specific energy asset.

**Parameters:**
- `asset-id`: Asset identifier

**Returns:** Asset data structure or none

### get-shareholder-position

Retrieves an investor's portfolio for a specific asset.

**Parameters:**
- `asset-id`: Asset identifier
- `holder`: Principal address of shareholder

**Returns:** Portfolio data structure or none

### get-performance-data

Retrieves operational metrics for an energy asset.

**Parameters:**
- `asset-id`: Asset identifier

**Returns:** Performance metrics structure or none

### get-governance-config

Retrieves voting configuration for an asset.

**Parameters:**
- `asset-id`: Asset identifier

**Returns:** Governance rules structure or none

### get-proposal-details

Retrieves information about a specific governance proposal.

**Parameters:**
- `asset-id`: Asset identifier
- `proposal-id`: Proposal identifier

**Returns:** Proposal data structure or none

## Error Codes

### Access Control
- `ERR-UNAUTHORIZED-ACCESS (401)`: Caller lacks required permissions
- `ERR-INSUFFICIENT-VOTING-POWER (405)`: Insufficient stake for action

### Asset Operations
- `ERR-ASSET-ALREADY-REGISTERED (402)`: Asset ID collision
- `ERR-INVALID-INVESTMENT (403)`: Invalid investment parameters
- `ERR-ASSET-NOT-FOUND (404)`: Asset does not exist
- `ERR-INSUFFICIENT-SHARES (405)`: Not enough shares available
- `ERR-TRANSFER-FAILED (406)`: STX transfer unsuccessful
- `ERR-RECORD-NOT-FOUND (407)`: Requested record missing
- `ERR-INVALID-ASSET-NAME (408)`: Asset name validation failed
- `ERR-UNSUPPORTED-ENERGY-TYPE (409)`: Energy type not recognized
- `ERR-INVALID-RECIPIENT (410)`: Transfer recipient invalid
- `ERR-SELF-TRANSFER-NOT-ALLOWED (411)`: Cannot transfer to self
- `ERR-ZERO-SHARES (412)`: Share quantity must be positive
- `ERR-INVALID-ASSET-STATE (416)`: Asset not in correct state
- `ERR-INVALID-ASSET-IDENTIFIER (418)`: Asset ID out of bounds

### Governance
- `ERR-PROPOSAL-ACTIVE (413)`: Proposal already in progress
- `ERR-VOTING-PERIOD-ENDED (414)`: Voting window closed
- `ERR-ALREADY-VOTED (415)`: Duplicate vote attempt
- `ERR-QUORUM-NOT-MET (417)`: Insufficient participation
- `ERR-INVALID-PROPOSAL-TYPE (419)`: Category validation failed
- `ERR-INVALID-DESCRIPTION (420)`: Description validation failed
- `ERR-INVALID-FUNDING-REQUEST (421)`: Funding amount invalid

## Governance Model

The DAO implements a stake-weighted voting system:

1. **Voting Power**: Proportional to share ownership (calculated with precision scaling)
2. **Proposal Creation**: Requires minimum 5% voting power to prevent spam
3. **Default Parameters**:
   - Quorum: 50% of total voting power
   - Approval Threshold: 75% of votes cast
   - Voting Period: 144 blocks
   - Timelock Period: 72 blocks after approval

4. **Proposal Lifecycle**:
   - Submission by qualified shareholder
   - Active voting period
   - Quorum and approval verification
   - Timelock period before execution

## Security Considerations

- Only the contract owner can distribute revenue
- Validation checks prevent invalid asset registration
- Self-transfers are blocked
- Share quantities must be positive and within available supply
- Asset state verification ensures operations occur on active projects
- Voting power requirements prevent spam proposals
- Geographic coordinates stored as signed integers for global coverage

## Usage Example

### Registering a New Solar Farm

```clarity
(contract-call? .renewable-energy-dao register-energy-project
  "Desert Sun Solar Farm"
  "solar"
  u1000000  ;; 1 million shares
  u100      ;; 100 microSTX per share
  33        ;; Latitude
  -116)     ;; Longitude
```

### Purchasing Shares

```clarity
(contract-call? .renewable-energy-dao purchase-shares
  u1        ;; Asset ID
  u5000)    ;; Buy 5,000 shares
```

### Creating a Governance Proposal

```clarity
(contract-call? .renewable-energy-dao create-proposal
  u1                              ;; Asset ID
  "maintenance"                   ;; Category
  "Upgrade inverter systems"      ;; Description
  u50000)                         ;; Funding request
```

### Checking Your Position

```clarity
(contract-call? .renewable-energy-dao get-shareholder-position
  u1           ;; Asset ID
  tx-sender)   ;; Your address
```

## Development Status

This smart contract provides core functionality for:
- Asset registration and management
- Share purchasing and portfolio tracking
- Revenue distribution infrastructure
- Proposal creation and configuration

Additional features can be implemented:
- Vote casting mechanism
- Revenue claiming function
- Share transfer between holders
- Proposal execution logic
- Performance metric updates
- Asset status transitions