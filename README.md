# Ajo — Onchain Rotating Savings on Arc

Trustless rotating savings circles (ajo, esusu, susu) powered by USDC on Arc Network.

## Features

- **Dashboard** — Balance overview, active circles, upcoming payout banner
- **Circles** — List of active and completed savings circles with progress bars
- **Circle Detail** — Rotation order, member status, contribute/collect with animated transaction flow
- **Activity** — Full transaction history with tx hashes
- **Profile** — Wallet info, network details, theme toggle, disconnect
- **Light/Dark Theme** — Toggle in profile or top bar, persisted to localStorage
- **Wallet Connect** — MetaMask integration with Arc Testnet auto-switch (falls back to demo mode)

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the repo
4. Vercel auto-detects the config — click **Deploy**
5. Done. Your app is live.

Or use the CLI:

```bash
npm i -g vercel
cd ajo-app
vercel
```

## Run Locally

```bash
npx serve public
```

Then open `http://localhost:3000`

## Project Structure

```
ajo-app/
├── public/
│   └── index.html      ← Complete app (all screens, routing, interactions)
├── vercel.json          ← Vercel deployment config
├── package.json
└── README.md
```

## Arc Testnet

- **RPC**: https://rpc.testnet.arc.network
- **Chain ID**: 44344 (0xACE8)
- **Explorer**: https://testnet.arcscan.app
- **Faucet**: https://faucet.circle.com

## What's Next (post-testnet)

1. Deploy `AjoCircle.sol` smart contract to Arc
2. Replace mock data with real contract reads via ethers.js
3. Add Privy for social login (email/phone wallet creation)
4. Add Chainlink VRF for verifiable random rotation order
5. Audit smart contract before mainnet launch

## Tech

- Pure HTML/CSS/JS — no framework, no build step, instant deploy
- CSS custom properties for theming
- Space Grotesk + Inter + JetBrains Mono typography
- localStorage for theme persistence
- MetaMask wallet_requestPermissions for real wallet connect

## License

MIT
