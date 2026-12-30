# SynVault — DAO Treasury Smart Contract System

**SynVault** is an Ethereum DAO treasury smart contract workspace built for the **Zero to One 24h Hackathon** (**Top 3 Winner**, team *Syntax Syndicate*). It provides an owner-governed, reentrancy-protected ETH vault with transparent on-chain deposit and withdrawal events for DAO treasury dashboards.

## Core Smart Contract (`contracts/SynVault.sol`)

Built with **Solidity `^0.8.28`** and **OpenZeppelin Contracts** (`Ownable`, `ReentrancyGuard`):

- **Open ETH Deposits:** Accepts direct ETH transfers (`receive()`) and explicit calls to `deposit()` (`nonReentrant`), requiring non-zero ETH values.
- **Role-Restricted Withdrawals:** Restricts treasury disbursements to the contract owner via `onlyOwner` and `nonReentrant`:
  - `withdraw(uint256 amount)` — transfers `amount` (in wei) to `owner()`.
  - `withdrawTo(address to, uint256 amount)` — transfers `amount` (in wei) to a specified recipient address.
- **On-Chain Activity & Balance Reads:**
  - Emits indexed `Deposit(address indexed from, uint256 amount, uint256 timestamp)` and `Withdraw(address indexed to, uint256 amount, uint256 timestamp)` events for frontend activity feeds.
  - Exposes `getTreasuryBalance()` to query total ETH held by the vault.

## Tech Stack

- **Smart Contracts:** Solidity `^0.8.28`, OpenZeppelin (`Ownable`, `ReentrancyGuard`)
- **Tooling & Testing:** Hardhat, TypeScript, Ethers.js v6, Mocha, Chai, Foundry `forge-std`
- **Network Config:** Local Hardhat simulation and Sepolia testnet support via environment variables

## Repository Structure

```text
SynVault/
├── contracts/
│   └── SynVault.sol        # Core DAO treasury vault contract
├── test/
│   └── SynVault.test.ts    # Contract tests (Chai / Ethers.js)
├── ignition/
│   └── modules/            # Hardhat Ignition deployment modules
├── scripts/                # Transaction utility scripts
├── hardhat.config.cjs      # Hardhat compiler & network configuration
└── package.json            # Project metadata and dependencies
```

## Local Setup

```bash
npm install
npx hardhat compile
npx hardhat test
```

> Configure local network variables in `.env` (never commit real mainnet/testnet private keys or RPC secrets).
