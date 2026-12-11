# Tano Finance

Tano Finance is a Next.js and TypeScript decentralized finance application for minting, redeeming, vault, and earn workflows across supported EVM and native chains.

## Development

```powershell
npm install
cp .env.example .env
npm run dev
```

The development server runs at `http://localhost:9002`.

## Commands

- `npm run dev` - Start the Next.js development server.
- `npm run build` - Create a production build.
- `npm run start` - Start the production server.
- `npm run typecheck` - Run the TypeScript compiler.
- `npm run lint` - Run the project typecheck as the lint gate.
- `npm run genkit:dev` - Start the Genkit development process.
- `npm run genkit:watch` - Start Genkit in watch mode.

## Project layout

- `src/app` - App Router pages, layouts, and API routes.
- `src/components` - Shared application and UI components.
- `src/contexts` - React context providers.
- `src/hooks` - Reusable React hooks.
- `src/lib` - Database, blockchain, wallet, and utility services.
- `src/abi` - Smart contract ABI files.
- `src/scripts` - Operational scripts.
- `docs` - Product and project documentation.

Copy `.env.example` and provide the database, Tatum, and WalletConnect values used by the environment.
