# StacksVault - Intelligent Asset Orchestration Protocol

[![Clarity Version](https://img.shields.io/badge/Clarity-3.0-blue.svg)](https://docs.stacks.co/clarity)
[![Bitcoin Layer](https://img.shields.io/badge/Built%20on-Bitcoin%20via%20Stacks-orange.svg)](https://stacks.co)
[![License](https://img.shields.io/badge/License-ISC-green.svg)](LICENSE)

> A sophisticated autonomous portfolio management ecosystem built on Bitcoin's security layer via Stacks, empowering users to deploy intelligent investment strategies with algorithmic rebalancing and risk-adjusted asset allocation.

## 🌟 Overview

StacksVault revolutionizes decentralized wealth management by combining Bitcoin's unmatched security with intelligent automation. Users deploy custom investment strategies across diverse token ecosystems, leveraging sophisticated algorithms for optimal asset allocation, automated rebalancing triggers, and dynamic risk management.

### Key Features

- **🔒 Bitcoin-Native Security**: Built on Stacks, inheriting Bitcoin's security guarantees
- **🤖 Intelligent Automation**: Algorithmic rebalancing with customizable triggers
- **⚖️ Dynamic Risk Management**: Risk-adjusted asset allocation strategies
- **🎯 Professional-Grade Controls**: Institutional-level security and transparency
- **💰 Gasless Rebalancing**: Efficient rebalancing mechanisms
- **🏛️ Complete Custody**: Users maintain full control of their assets

## 🏗️ Architecture

### Smart Contract Overview

The StacksVault protocol consists of a single, comprehensive Clarity smart contract that manages:

- **Portfolio Creation & Management**: Multi-asset portfolio orchestration
- **Asset Allocation**: Percentage-based target allocations with validation
- **Rebalancing Logic**: Time-based and threshold-based rebalancing triggers
- **Access Control**: Owner-based permissions with protocol administration
- **Fee Management**: Transparent fee structure with basis point precision

### Core Data Structures

```clarity
;; Portfolio metadata and status tracking
Portfolios: uint -> {
  owner: principal,
  created-at: uint,
  last-rebalanced: uint,
  total-value: uint,
  active: bool,
  token-count: uint
}

;; Individual asset allocations within portfolios
PortfolioAssets: {portfolio-id: uint, token-id: uint} -> {
  target-percentage: uint,
  current-amount: uint,
  token-address: principal
}

;; User portfolio registry for efficient querying
UserPortfolios: principal -> (list 20 uint)
```

## 🚀 Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Stacks development environment
- [Node.js](https://nodejs.org/) v18+
- [TypeScript](https://www.typescriptlang.org/) for testing

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/davidokusanya/stacks-vault.git
   cd stacks-vault
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify setup**

   ```bash
   clarinet check
   ```

### Quick Start

1. **Check contract syntax**

   ```bash
   clarinet check
   ```

2. **Run tests**

   ```bash
   npm test
   ```

3. **Deploy to Devnet**

   ```bash
   clarinet integrate
   ```

## 📋 Usage Examples

### Creating a Portfolio

```clarity
;; Create a diversified portfolio with 60% Token A, 40% Token B
(contract-call? .stacks-vault create-portfolio
  (list 'SP1234...TOKENA 'SP5678...TOKENB)
  (list u6000 u4000) ;; 60% and 40% in basis points
)
```

### Rebalancing a Portfolio

```clarity
;; Trigger portfolio rebalancing
(contract-call? .stacks-vault rebalance-portfolio u1)
```

### Updating Asset Allocation

```clarity
;; Update Token A allocation to 50%
(contract-call? .stacks-vault update-portfolio-allocation
  u1    ;; portfolio-id
  u0    ;; token-id (Token A)
  u5000 ;; 50% in basis points
)
```

### Querying Portfolio Data

```clarity
;; Get portfolio information
(contract-call? .stacks-vault get-portfolio u1)

;; Get user's portfolios
(contract-call? .stacks-vault get-user-portfolios 'SP1234...USER)

;; Check rebalancing requirements
(contract-call? .stacks-vault calculate-rebalance-amounts u1)
```

## 🔧 API Reference

### Public Functions

#### `create-portfolio`

Creates a new portfolio with specified token allocations.

**Parameters:**

- `initial-tokens`: List of principal addresses (max 10 tokens)
- `percentages`: List of allocation percentages in basis points

**Returns:** `(response uint uint)` - Portfolio ID on success

#### `rebalance-portfolio`

Executes rebalancing for the specified portfolio.

**Parameters:**

- `portfolio-id`: Unique portfolio identifier

**Returns:** `(response bool uint)` - Success confirmation

#### `update-portfolio-allocation`

Updates target allocation percentage for a specific asset.

**Parameters:**

- `portfolio-id`: Portfolio identifier
- `token-id`: Asset identifier within portfolio
- `new-percentage`: New allocation percentage in basis points

**Returns:** `(response bool uint)` - Success confirmation

### Read-Only Functions

#### `get-portfolio`

Retrieves complete portfolio information.

#### `get-portfolio-asset`

Gets specific asset details within a portfolio.

#### `get-user-portfolios`

Fetches all portfolios owned by a user.

#### `calculate-rebalance-amounts`

Calculates rebalancing requirements and timing.

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | ERR-NOT-AUTHORIZED | Unauthorized access attempt |
| u101 | ERR-INVALID-PORTFOLIO | Portfolio not found or inactive |
| u102 | ERR-INSUFFICIENT-BALANCE | Insufficient token balance |
| u103 | ERR-INVALID-TOKEN | Invalid token address |
| u104 | ERR-REBALANCE-FAILED | Rebalancing operation failed |
| u105 | ERR-PORTFOLIO-EXISTS | Portfolio already exists |
| u106 | ERR-INVALID-PERCENTAGE | Invalid percentage value |
| u107 | ERR-MAX-TOKENS-EXCEEDED | Maximum tokens per portfolio exceeded |
| u108 | ERR-LENGTH-MISMATCH | Token and percentage list length mismatch |
| u109 | ERR-USER-STORAGE-FAILED | Failed to update user storage |
| u110 | ERR-INVALID-TOKEN-ID | Invalid token identifier |

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Structure

```
tests/
├── stacks-vault.test.ts     # Main contract tests
└── integration/             # Integration test suite
    ├── portfolio-creation.ts
    ├── rebalancing.ts
    └── asset-management.ts
```

### Writing Tests

Example test structure:

```typescript
import { describe, expect, it } from "vitest";

describe("StacksVault Portfolio Management", () => {
  it("should create portfolio successfully", () => {
    const { result } = simnet.callPublicFn(
      "stacks-vault",
      "create-portfolio",
      [
        Cl.list([Cl.standardPrincipal(tokenA), Cl.standardPrincipal(tokenB)]),
        Cl.list([Cl.uint(6000), Cl.uint(4000)])
      ],
      wallet1
    );
    expect(result).toBeOk(Cl.uint(1));
  });
});
```

## 🔐 Security Considerations

### Access Control

- Portfolio ownership is strictly enforced
- Protocol administration requires owner authorization
- Self-assignment prevention in ownership transfers

### Validation

- Comprehensive input validation for all parameters
- Percentage bounds checking (0-10000 basis points)
- Token count limits (max 10 tokens per portfolio)
- List length matching for tokens and percentages

### Best Practices

- Always validate portfolio ownership before operations
- Check portfolio active status before rebalancing
- Ensure percentage allocations sum correctly
- Implement proper error handling in client applications

## 🗺️ Roadmap

### Phase 1: Core Protocol ✅

- [x] Portfolio creation and management
- [x] Basic rebalancing functionality
- [x] Asset allocation updates
- [x] Comprehensive testing suite

### Phase 2: Advanced Features 🚧

- [ ] Automated rebalancing triggers
- [ ] Fee collection mechanisms
- [ ] Multi-signature support
- [ ] Portfolio templates

### Phase 3: Integration & Scaling 📋

- [ ] DEX integration for automated swaps
- [ ] Oracle price feeds integration
- [ ] Frontend application
- [ ] Mobile wallet support

### Phase 4: Advanced Strategies 🔮

- [ ] Risk management algorithms
- [ ] Performance analytics
- [ ] Social trading features
- [ ] Yield farming integration

## 🤝 Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass: `npm test`
6. Commit your changes: `git commit -m 'Add amazing feature'`
7. Push to the branch: `git push origin feature/amazing-feature`
8. Open a Pull Request

### Code Standards

- Follow Clarity best practices
- Maintain comprehensive test coverage
- Use clear, descriptive comments
- Follow the existing code style

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

---

### Built with ❤️ on Bitcoin via Stacks
