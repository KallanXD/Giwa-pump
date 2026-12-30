# GIWA PUMP testnet checklist

## Local setup

- Node.js 20+
- Run `npm install`
- Run `npm run dev`
- Open the Vite URL and connect a test wallet.
- Verify the wallet reports chain ID 91342 before using GIWA Sepolia features.

## Netlify

Import this repository. Set production branch `main`, build command `npm run build`, and publish directory `dist`.

## Required before enabling real SDK transactions

1. Verify exact SDK 0.4.4 exports and TypeScript declarations.
2. Load its pinned deployment catalog; never invent contract addresses.
3. Verify runtime deployment attestation and chain ID.
4. Discover approved launch Config, supported fee presets and recipients.
5. Quote configured market operations and show price, slippage, gas and protocol/owner fees.
6. Implement token creation, bonding-curve buy/sell and graduation/migration plans.
7. Reject unsupported fee selections and invalid terminal-dust trades.
8. Keep transaction previews separate from explicit wallet-signing confirmation.
9. Verify receipts and resulting on-chain state after confirmed transactions.

## Current status

This commit is a frontend scaffold. SDK market discovery, live quotes, token creation, curve trading, fee calculation and graduation/migration are not implemented. The UI does not submit transactions. Do not treat local previews as executable quotes.
