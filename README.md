# Polygoonz-Contracts

Upgradeable smart contracts for the Polygoonz NFT collection.

## Overview

This Hardhat project implements the on-chain layer for Polygoonz: an ERC-721 base NFT contract with minting controls, a companion ERC-1155 items layer, and a controller contract coordinating interactions between them. Contracts use OpenZeppelin upgradeable proxies for safe iteration after deployment.

## Tech Stack

- Solidity 0.8.x
- Hardhat
- OpenZeppelin Contracts + Upgrades
- Ethers.js

## Contracts

| Contract | Description |
|----------|-------------|
| `GoonzBases` | ERC-721 base NFT collection |
| `GoonzItems` | ERC-1155 items layer |
| `Pals` | Companion NFT contract |
| `GoonzControler` | Controller coordinating contract interactions |

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/deploy721.js` | Deploy GoonzBases |
| `scripts/deploy1155.js` | Deploy GoonzItems |
| `scripts/deployPals.js` | Deploy Pals |
| `scripts/upgrade721.js` | Upgrade GoonzBases proxy |
| `scripts/upgradePals.js` | Upgrade Pals proxy |

## Prerequisites

- Node.js
- `.env` file with deployment keys (see `hardhat.config.js`)

## Setup

```bash
npm install
```

Create a `.env` file with:

| Variable | Description |
|----------|-------------|
| `PRIVATE_KEY` | Deployer wallet private key |
| `ALCHEMY_API_KEY` | Alchemy API key for RPC |
| `ETHERSCAN_KEY` | Polygonscan API key for verification |

## Usage

Compile contracts:

```bash
npx hardhat compile
```

Run tests:

```bash
npx hardhat test
```

Deploy to a network:

```bash
npx hardhat run scripts/deploy721.js --network mumbai
npx hardhat run scripts/deploy1155.js --network mumbai
npx hardhat run scripts/deployPals.js --network mumbai
```

Upgrade an existing proxy:

```bash
npx hardhat run scripts/upgrade721.js --network mumbai
```
