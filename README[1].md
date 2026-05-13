# Y — The People's Platform

A working prototype of a voluntary global shadow assembly for direct democracy, transparency, and AI-facilitated deliberation.

## What This Fixes From the Original

### Security
- **API keys are server-side only** — Claude calls go through `/api/chat` proxy route
- **No exposed credentials** in client bundle
- **Rate limiting ready** — add middleware to API routes
- **Input validation** on all endpoints

### Honesty
- **"Cryptographically verified"** replaced with **"Recorded · Timestamped · Open data"**
- **"2.4M entities"** replaced with **"sample entities for demonstration"**
- **Voice notes** clearly labeled as demo-only (not uploaded)
- **No false claims** about identity verification — session-based voting with transparent limitations

### Functionality
- **Real vote persistence** via JSON file (upgradeable to PostgreSQL/Supabase)
- **Session-based duplicate prevention** — simple fingerprint, not secure but honest
- **Live vote totals** fetched from backend
- **Error handling** on all async operations
- **TypeScript** throughout with proper interfaces

## Tech Stack
- Next.js 15 (App Router)
- React 19
- TypeScript
- File-system persistence (JSON)

## Setup

```bash
npm install
npm run dev
```

For AI deliberation, add your Anthropic API key:

```bash
export ANTHROPIC_API_KEY=your_key_here
```

Without the key, the deliberation AI runs in **demo mode** with a simulated response.

## Deployment

### Vercel (Recommended)
```bash
npm i -g vercel
vercel --prod
```

Set `ANTHROPIC_API_KEY` in Vercel dashboard → Environment Variables.

### Self-hosted
```bash
npm run build
npm start
```

## Production Roadmap

1. **Database**: Replace JSON file with PostgreSQL + Prisma or Supabase
2. **Identity**: Add Web3 wallet login (ENS, Lens) or OAuth + government ID verification
3. **Cryptography**: Add Merkle tree vote anchoring to Ethereum/Base for tamper-proof records
4. **Voice transcription**: Integrate Whisper API (server-side) or browser-based Web Speech API
5. **Transparency API**: Connect to OpenCorporates, OpenSecrets, or custom scraped database
6. **Rate limiting**: Add Upstash Redis or Vercel KV for API throttling
7. **Monitoring**: Add Sentry for error tracking, Plausible for privacy-respecting analytics

## License
MIT — Open source, no owner.
