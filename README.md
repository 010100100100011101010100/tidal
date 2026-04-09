# Tidal

Tidal is a hackathon-ready wallet intelligence terminal for the Liquify Indexer API. It tracks coordinated wallet movement into newly indexed contracts, scores swarm conviction, and exposes a premium execution route through an x402-style paywall on Base Sepolia.

## Stack

- Next.js App Router with TypeScript
- Tailwind CSS with a custom editorial UI
- Prisma schema for Neon/Postgres, with an in-memory seeded fallback for local demo mode
- `viem` for signed demo payment payloads and Base Sepolia execution receipts
- Vitest for unit coverage of scoring, normalization, freshness, and the x402 handshake helpers

## Demo flow

1. Seeded watchlist loads with wallet dossiers, contract intel, and swarm signals.
2. `Launch Judge Demo` injects a fresh Liquify-style indexed contract into the feed.
3. `Liquify Index` accepts any valid EVM address and builds synthetic or live provider-backed intel.
4. `Simulate on Base Sepolia` returns a dry-run execution receipt.
5. `Unlock via x402` hits the protected execute route through a brokered demo payer and returns a paid receipt.

## Environment

Copy `.env.example` to `.env.local` and set the values you have:

- `DATABASE_URL`: enables Prisma/Postgres persistence. When omitted, the app uses a seeded in-memory store.
- `LIQUIFY_API_URL` and `LIQUIFY_API_KEY`: enable the generic Liquify HTTP adapter.
- `DEMO_PAYER_PRIVATE_KEY`: enables signed demo payment payloads for the protected execute route.
- `X402_PAY_TO`, `X402_PRICE_USD`, `X402_NETWORK`: configure the paywall metadata returned by the execution endpoint.

## Scripts

```bash
npm install
npm run prisma:generate
npm run dev
```

Additional scripts:

```bash
npm run lint
npm run test
npm run build
```

## Notes

- The codebase preserves explicit `IndexerProvider` and `ActionProvider` boundaries so you can swap the mock/demo flows for real Liquify and live execution logic.
- The execute flow currently uses an x402-style 402 handshake plus a signed demo payer. If you have a preferred facilitator or official x402 middleware already provisioned, replace the protocol helper with that adapter instead of changing the rest of the app.
