# Groovely (Grooveli)

**A Web3 music licensing, streaming, and live listening-room platform built on Polygon.**

Groovely connects independent music creators and fans directly. Artists can upload tracks, define on-chain editions and collaborator revenue splits, and settle sales immediately in USDC — while listeners can discover music, collect ERC-1155 editions, and join live, synchronized listening rooms without needing crypto experience to sign up.

> **Naming note:** The codebase uses both **Groovely** (brand/monorepo/UI) and **Grooveli** (smart contract `GrooveliMusic1155` and metadata).

---

## The Problem It Solves

Traditional music streaming and distribution platforms create four core friction points for independent artists and listeners:

1. **Delayed payouts & opaque splits** — Creators often wait months for royalty statements, and collaborators rely on manual off-chain accounting. Groovely moves edition sales and contributor splits on-chain (`GrooveliMusic1155`), distributing USDC automatically in the same transaction as every mint.
2. **High Web3 onboarding friction** — Most decentralized apps require seed phrases, browser extensions, and native gas tokens upfront. Groovely combines **Privy** (Google, email, or wallet login with automatic embedded wallets) and **ZeroDev Kernel** smart accounts (ERC-4337 Account Abstraction v0.7) so newcomers can get started in seconds.
3. **Disconnected discovery & community** — Standard streaming players isolate listening from live artist interaction. Groovely provides real-time **Listening Rooms** with synchronized playback, chat, speaker roles, and WebRTC voice signaling.
4. **Weak ownership & preview-to-purchase flow** — Groovely pairs cloud media delivery with a 40-second preview limit for unpurchased tracks (`PreviewLimitModal`), unlocking full access once a listener holds the track's ERC-1155 edition.

---

## Key Features

### For Creators
- **Track Upload & Metadata Studio** (`/dashboard/upload`) — Upload audio and cover art (stored via Cloudinary) with BPM, key, ISRC, genre/category, tags, explicit flag, usage rights, and pricing/royalty configuration.
- **One-Transaction On-Chain Publishing** (`/dashboard/upload/mint`) — Call `publishSong()` on `GrooveliMusic1155` to pin metadata to IPFS (via Pinata), register collaborator splits (up to 20 wallets, basis points summing to 100%), and create an edition in a single transaction.
- **Edition Tiers** — Support for `open`, `fan`, `collector`, and `founder` editions with either finite or unlimited supply and USDC pricing.
- **Collaborator Invitations** (`/dashboard/invitations`) — Invite co-creators and let them accept or decline split invitations before publishing.
- **Creator Analytics & Earnings** (`/dashboard`, `/dashboard/analytics`, `/dashboard/earnings`) — Track monthly plays, listeners, earnings, top-performing tracks, and transaction history.
- **Live Listening Rooms** (`/dashboard/rooms`, `/rooms/[id]`) — Create, schedule, start, cancel, or end live sessions with room cover art, playlist queuing, moderation controls (mute, mute-all, chat lock, kick), and speaker role promotion (`host`, `cohost`, `speaker`, `listener`).

### For Fans & Listeners
- **Discovery & Marketplace** (`/explore`, `/marketplace`, `/marketplace/[id]`) — Browse trending, personalized (`for-you`), and category-filtered tracks with a persistent global audio player and shopping cart overlay.
- **40-Second Preview & On-Chain Minting** — Stream previews before buying, then approve USDC and mint an ERC-1155 edition directly from the UI (`useMint`).
- **Library & Creator Following** (`/library`, `/creator/[username]`) — Save tracks, view purchased editions, and follow artists.
- **Embeddable Player** (`/embed/[id]`) — Shareable embedded track views.
- **Interactive Listening Rooms** (`/rooms`, `/rooms/[id]`) — Join live or scheduled rooms with synced audio playback, live chat, hand raising, and WebRTC voice signaling.

---

## Architecture

Groovely is a **Turborepo + pnpm** monorepo combining a Next.js frontend, a NestJS API & WebSocket server, and Solidity smart contracts on Polygon.

```mermaid
flowchart LR
  Web["apps/web (Next.js 16)"] -->|"/api/* proxy"| API["api (NestJS 10)"]
  Web -->|"Socket.IO /rooms"| WS["ListeningRoomGateway"]
  Web -->|"Privy + ZeroDev + Wagmi"| Chain["Polygon / Amoy (GrooveliMusic1155)"]
  API --> DB["PostgreSQL (Supabase-compatible)"]
  API --> Cloudinary["Cloudinary (audio & images)"]
  API --> Pinata["Pinata (IPFS metadata)"]
```

### Monorepo Structure

```text
.
├── apps/web          # Next.js 16 (App Router), React 19, Tailwind CSS v4, Wagmi v3, Viem v2, Privy, ZeroDev
├── api               # NestJS 10 REST API, Socket.IO gateway, PostgreSQL (pg), Passport/JWT/Google OAuth, Cloudinary, Pinata
├── contracts         # Hardhat, Solidity 0.8.24 (Cancun, viaIR), OpenZeppelin v5, TypeChain (ethers v6)
├── packages/shared   # Shared workspace package (@grovely/shared — placeholder)
├── turbo.json        # Turborepo task pipeline
└── pnpm-workspace.yaml
```

### Smart Contract Overview (`contracts/contracts/GrooveliMusic1155.sol`)

- **Standards:** ERC-1155, `ERC1155Supply`, ERC-2981 (secondary royalties), `Ownable`, `ReentrancyGuard`.
- **Payment token:** USDC (6 decimals).
- **Upload fee:** `2.50 USDC` (`UPLOAD_FEE = 2_500_000`) paid to `platformWallet` on `createSong()` and `publishSong()`.
- **Primary sale split:** On `mint(editionId, amount)`, the contract takes a **5% platform fee** (`platformFeeBps = 500`, configurable up to 10%) and immediately transfers the remaining **95%** across the song's registered contributors (or directly to the song creator if no contributors are configured).
- **Secondary royalty:** Sets ERC-2981 royalty to **10%** (`1000` bps) pointing to `platformWallet`.
- **Networks:** Polygon Amoy Testnet (`chainId: 80002`) and Polygon Mainnet (`chainId: 137`).

---

## Backend API Modules (`api/src`)

All HTTP routes are prefixed with `/api` (except `/health`).

| Module | Route Prefix / Namespace | Purpose |
| :--- | :--- | :--- |
| `auth` | `/api/auth` | Wallet nonce/signup/login, Google OAuth 2.0, JWT issuance (`7d`), `/me` |
| `profile` | `/api/profile` | User profile management |
| `track` | `/api/creator/tracks`, `/api/tracks`, `/api/library` | Track CRUD, Cloudinary uploads, stream logging, saved library |
| `minting` | `/api/songs`, `/api/creator/invitations`, `/api/mint/confirm`, `/api/my/purchases` | Song/edition records, contributor splits & invitations, on-chain ID sync, mint confirmation, purchase gating |
| `market` | `/api/market` | Trending, personalized `for-you`, category, and track detail feeds |
| `creator` | `/api/creator` | Dashboard stats, tracks, and transactions |
| `fan` | `/api/fan` | Trending/recent tracks, creator discovery, follow/unfollow, recommendations |
| `analytics` | `/api/analytics` | Monthly plays, earnings, listeners, and top tracks |
| `listening-room` | `/api/rooms` & Socket.IO `/rooms` | Room lifecycle, cover uploads, playlists, synced playback, chat, hand raises, roles, moderation, WebRTC signaling |
| `cloudinary` / `ipfs` / `database` | Internal services | Media storage, Pinata IPFS pinning (with mock CID fallback if unconfigured), PostgreSQL pool |

---

## Getting Started

### Prerequisites

- **Node.js** 20+
- **pnpm** 9.15.4 (`corepack enable` or `npm install -g pnpm@9.15.4`)
- **PostgreSQL** database (e.g., Supabase)
- Accounts/keys for the services you plan to use: **Privy**, **ZeroDev**, **Cloudinary**, **Pinata** (optional locally — falls back to mock IPFS URIs), and **Google OAuth** (optional).

### 1. Install Dependencies

From the repository root:

```bash
pnpm install
```

### 2. Configure Environment Variables

Create the following `.env` files using each package's `.env.example` as a reference:

#### Backend — `api/.env`

```env
PORT=5000
NODE_ENV=development
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
JWT_SECRET=replace_with_a_strong_secret
CLIENT_URL=http://localhost:3000

# Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback

# Cloudinary (audio & image storage)
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret

# Pinata (optional in local dev; falls back to mock ipfs:// URIs if omitted)
PINATA_JWT=your-pinata-jwt-token
PINATA_API_KEY=your-pinata-api-key
PINATA_API_SECRET=your-pinata-api-secret
```

#### Frontend — `apps/web/.env.local`

```env
NEXT_PUBLIC_API_URL=http://localhost:5000

# Polygon Mainnet (137) or Polygon Amoy Testnet (80002)
NEXT_PUBLIC_CHAIN_ID=80002
NEXT_PUBLIC_CONTRACT_ADDRESS=your_deployed_contract_address
NEXT_PUBLIC_USDC_ADDRESS=0x41E94Eb019C0762f9Bfcf9Fb1E58725BfB0e7582

# WalletConnect, Privy & ZeroDev Account Abstraction
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=your_walletconnect_project_id
NEXT_PUBLIC_PRIVY_APP_ID=your_privy_app_id
NEXT_PUBLIC_ZERODEV_PROJECT_ID=your_zerodev_project_id
```

> **Note:** `apps/web` renders a built-in setup screen if `NEXT_PUBLIC_PRIVY_APP_ID` or `NEXT_PUBLIC_ZERODEV_PROJECT_ID` is missing or left as the placeholder value.

#### Smart Contracts — `contracts/.env`

```env
DEPLOYER_PRIVATE_KEY=your_wallet_private_key
POLYGON_AMOY_RPC=https://rpc-amoy.polygon.technology
POLYGON_RPC=https://polygon-rpc.com
POLYGONSCAN_API_KEY=your_polygonscan_api_key
USDC_AMOY=0x41E94Eb019C0762f9Bfcf9Fb1E58725BfB0e7582
USDC_POLYGON=0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359
PLATFORM_WALLET=your_platform_wallet_address
```

### 3. Initialize the Database

```bash
node api/scripts/init-db.js
```

> Additional incremental schema alteration scripts live in `api/scripts/alter-db*.js` for tables/columns added after initial setup.

### 4. Run Locally

```bash
# Run web + api via Turborepo
pnpm dev

# Or run individually
pnpm --filter api dev
pnpm --filter web dev
```

- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:5000/api` (health check: `http://localhost:5000/health`)

The Next.js app also includes a server-side proxy at `apps/web/src/app/api/[...path]/route.ts` that forwards `/api/*` requests to `NEXT_PUBLIC_API_URL`.

---

## Smart Contract Workflows

```bash
# Compile contracts
pnpm --filter grooveli-contracts compile

# Run Hardhat test suite
pnpm --filter grooveli-contracts test

# Deploy to Polygon Amoy testnet
pnpm --filter grooveli-contracts deploy:amoy

# Deploy to Polygon mainnet
pnpm --filter grooveli-contracts deploy:polygon

# Verify on PolygonScan (Amoy)
pnpm --filter grooveli-contracts verify:amoy
```

Deployments are written to `contracts/deployments/deployment-<chainId>-<timestamp>.json` and `contracts/deployments/latest-<chainId>.json`. Copy the printed contract address into `NEXT_PUBLIC_CONTRACT_ADDRESS` in `apps/web/.env.local`.

---

## Build & Deployment

- **Frontend (`apps/web`):** Configured for both Vercel (`vercel.json`) and Netlify (`netlify.toml`).
  ```bash
  pnpm build
  ```
- **Backend (`api`):**
  ```bash
  pnpm --filter api build
  pnpm --filter api start:prod
  ```
- **Note on root `Dockerfile`:** The root `Dockerfile` references a legacy `Backend/pom.xml` (Spring Boot) project that is no longer in this repository. The active backend service is the NestJS app under `api/`.

---

## License

ISC (per root `package.json`).
