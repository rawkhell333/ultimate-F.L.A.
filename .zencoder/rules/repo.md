---
description: Repository Information Overview
alwaysApply: true
---

# Repository Information Overview

## Repository Summary

This repository contains a Flash Loan Arbitrage (F.L.A.) project with a focus on blockchain development. The main component is a Hardhat 3 Beta project that demonstrates Ethereum smart contract development, testing, and deployment with a focus on Optimism (OP) chain integration.

## Repository Structure

The repository is organized with a main Hardhat project for blockchain development and appears to have additional components for a larger Flash Loan Arbitrage system.

### Main Repository Components

- **Hardhat Project**: Ethereum smart contract development environment with Solidity contracts, tests, and deployment scripts
- **Configuration Files**: Environment configuration for blockchain network connections and API keys

## Projects

### Hardhat Blockchain Project

**Configuration File**: hardhat/package.json

#### Language & Runtime

**Language**: TypeScript, Solidity
**Solidity Version**: 0.8.28
**Build System**: Hardhat 3 Beta
**Package Manager**: npm/yarn

#### Dependencies

**Main Dependencies**:

- hardhat: ^3.0.3
- viem: ^2.37.1
- @nomicfoundation/hardhat-ignition: ^3.0.1
- @nomicfoundation/hardhat-toolbox-viem: ^5.0.0

#### Build & Installation

```bash
cd hardhat
npm install
```

#### Smart Contracts

**Main Contract**: Counter.sol - A simple counter contract with increment functions
**Contract Features**:

- Basic counter functionality with event emission
- Support for incrementing by specific values

#### Testing

**Framework**: Node.js native test runner (node:test) with viem
**Test Location**: hardhat/test
**Naming Convention**: [ContractName].ts
**Run Command**:

```bash
npx hardhat test
# Or selectively:
npx hardhat test solidity
npx hardhat test nodejs
```

#### Deployment

**Framework**: Hardhat Ignition
**Module**: hardhat/ignition/modules/Counter.ts
**Networks**: Local, Sepolia, Optimism (OP)
**Deployment Command**:

```bash
# Local deployment
npx hardhat ignition deploy ignition/modules/Counter.ts
- Optional: ALCHEMY_API_KEY, INFURA_API_KEY, ETHERSCAN_API_KEY

> **Security Note:** Always keep your private keys secure and never commit them to version control. Use environment variables or secret management tools to handle sensitive information.
npx hardhat ignition deploy --network sepolia ignition/modules/Counter.ts
```

#### Network Configuration

**Supported Networks**:

- hardhatMainnet (L1 simulation)
- hardhatOp (Optimism simulation)
- sepolia (testnet)

#### Environment Variables

**Required Variables**:

- SEPOLIA_PRIVATE_KEY: Private key for Sepolia transactions
- SEPOLIA_RPC_URL: RPC endpoint for Sepolia network
- Optional: ALCHEMY_API_KEY, INFURA_API_KEY, ETHERSCAN_API_KEY**Required Variables**:
- SEPOLIA_PRIVATE_KEY: Private key for Sepolia transactions
- SEPOLIA_RPC_URL: RPC endpoint for Sepolia network
- Optional: ALCHEMY_API_KEY, INFURA_API_KEY, ETHERSCAN_API_KEY
