# GIWA PUMP

A testnet-first token launchpad for **GIWA Sepolia** (chain ID **91342**) using the exact Ammora SDK version **0.4.4**.

## Local setup

```bash
npm install
npm run dev
```

Build with `npm run build`.

## Netlify

- Production branch: `main`
- Build command: `npm run build`
- Publish directory: `dist`

## Preferences

- Project: GIWA PUMP
- Preferred owner fee: 1.5%, only if supported by the approved launch Config.

## Safety and implementation status

Do not hardcode deployment addresses or assume the preferred fee is allowed. Load the pinned SDK deployment catalog, verify runtime deployments, read the approved Config and its fee recipients/presets, and quote the configured market before constructing transactions. Every plan must show expected fees before wallet signature and remain preview-only until explicit confirmation.

The initial scaffold is not a complete launchpad. Live token creation, bonding-curve buy/sell, live quotes, fee calculations, graduation and migration workflows must be implemented and tested against the exact SDK package before use. No transaction is sent by this initial scaffold.

See [docs/TESTNET.md](docs/TESTNET.md) for the staged testnet checklist.
