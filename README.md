# BugBountyX

An ERC-20 based bug bounty platform on Ethereum (Sepolia testnet). Companies post security challenges and fund them with BBX tokens, hackers submit vulnerability reports, and the platform admin reviews them. Accepted reports are paid out automatically from the escrowed pool.

## Features

- **BBXToken**: ERC-20 reward token with a testnet faucet.
- **BugBountyX**: challenge creation, token escrow, joining, report submission, admin review and payout, challenge closing with refund, and an on-chain leaderboard.
- Built with OpenZeppelin (`Ownable`, `ReentrancyGuard`).
- React + Vite + ethers.js frontend that works with MetaMask.

## How it works

1. A company creates a challenge.
2. The company calls `approve()` on the token, then `fundChallenge()` to add BBX to the pool. Funds are held by the contract via `transferFrom`.
3. A hacker joins the challenge and calls `submitReport()`.
4. The admin (contract owner) calls `reviewReport()`. If the report is accepted, the contract sends the reward to the hacker with `transfer`.
5. Every payout is a visible `Transfer` event on Sepolia.

## Project structure

```
contracts/   BBXToken.sol, BugBountyX.sol
test/        Hardhat tests (valid and invalid scenarios)
scripts/     deploy.js (writes addresses to frontend/.env)
frontend/    React + Vite UI
```

## Getting started

```bash
npm install
npx hardhat test                 # run the test suite
cp .env.example .env             # add your Sepolia RPC URL and deployer private key
npm run deploy:sepolia           # deploy and write addresses to frontend/.env
cd frontend && npm install && npm run dev
```

The deployer wallet becomes the **admin**. Use other MetaMask accounts as the company and the hacker.

**Never commit your `.env` file or share your private key.** Use a throwaway wallet for testnets.

## Demo flow

1. Admin deploys the contracts.
2. Company: get test BBX, create a challenge, add BBX to the pool.
3. Hacker: join the challenge, submit a report.
4. Admin: open the Reports tab, then accept and pay (or reject).
5. Check the hacker balance, the leaderboard, and the Transfer transaction on sepolia.etherscan.io.

## Tech stack

Solidity 0.8.24, Hardhat, OpenZeppelin, React, Vite, ethers v6.
