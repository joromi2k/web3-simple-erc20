# web3-simple-erc20
Simple ERC-20 token smart contract for Canopy testnet participation and Web3 learning
# Canopy Testnet ERC-20 Token Demo

A beginner-friendly Solidity smart contract for a basic ERC-20 token, inspired by Canopy Network testnet appchain tokenomics. Deploy on testnets like Sepolia for practice.

## Features
- Standard ERC-20 functions (transfer, approve, balanceOf).
- Mintable by owner.
- Total supply: 1,000,000 tokens.

## Tech Stack
- Solidity ^0.8.20
- OpenZeppelin Contracts (secure base).
- Hardhat for local testing/deploy.

## Quick Deploy
1. Clone: `git clone https://github.com/YOUR_USERNAME/canopy-testnet-token.git`
2. Install: `npm install`
3. Compile & deploy to testnet: `npx hardhat run scripts/deploy.js --network sepolia`

## Contract Code
See `/contracts/CanopyToken.sol`.

## License
MIT
