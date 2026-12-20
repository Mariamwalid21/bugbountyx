# BugBountyX - ERC-20 Bug Bounty Platform

**Contracts**: `BBXToken` (ERC-20 reward token + testnet faucet), `BugBountyX` (challenges, reports, payouts, leaderboard).
**Flow**: company creates challenge -> approve() + fundChallenge() with BBX -> hacker joins -> submitReport() -> admin (contract owner) reviewReport() -> contract transfers BBX to hacker.
**ERC-20 integration**: rewards are escrowed in the contract via transferFrom and paid out via transfer; every payout is a visible Transfer event on Sepolia.

## Run
```
npm install
npx hardhat test                      # 9 tests, valid + invalid scenarios
cp .env.example .env                  # add Sepolia RPC URL + deployer key (needs Sepolia ETH)
npm run deploy:sepolia                # writes addresses to frontend/.env
cd frontend && npm install && npm run dev
```
The deployer wallet is the **admin**. Use other MetaMask accounts as company and hacker.

## Demo script
1. Admin: deploy. 2. Company: Get test BBX -> Create challenge -> Add BBX to pool.
3. Hacker: Join -> Submit report. 4. Admin: Reports tab -> Accept and pay (or Reject).
5. Show hacker balance, Leaderboard, and the Transfer tx on sepolia.etherscan.io.
