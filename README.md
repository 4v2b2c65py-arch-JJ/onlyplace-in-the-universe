# onlyplace-in-the-universe

**ETH Chain Trade Hub** — The only place in the universe where knowledge is maximized and profits are captured at their absolute peak.

## 🌐 Live Deployment

**Vercel Portal:** https://fast-platinum-7q5wwz1.tmp.now

*Temporary anonymous deployment (expires in 60 minutes). Claim at: https://vercel.com/claim-deployment?code=50f0b0ce-66c8-4163-8e86-1c60b2c1e409*

**MCP Endpoint:** https://fast-platinum-7q5wwz1.tmp.now/mcp

## 📡 API Endpoints

The UI connects to the ETH Chain Layer 4 Mainnet via RPC:

- **RPC:** `http://localhost:8545` (Chain ID: 10004)
- **P2P:** `http://localhost:30303`
- **Protocol API:** `http://localhost:3000/protocol/*`
- **Go Node Management:** `http://localhost:3000/go-node/*`

## 🔌 MCP Support

Model Context Protocol (MCP) integration for AI agents:

```json
{
  "mcpServers": {
    "ethchain-trade": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://fast-platinum-7q5wwz1.tmp.now/mcp"]
    }
  }
}
```

MCP Tools Available:
- `get_market_data` — Real-time prices, orderbook, recent trades
- `execute_trade` — Buy/Sell with market/limit orders
- `get_knowledge_metrics` — Knowledge Index, Alpha Capture, Signal Quality, Risk-Adjusted
- `get_profit_counters` — Daily/Weekly/Monthly/All-Time/Trade/Streak max returns
- `get_balance` — Available balances for all symbols

## 🎯 Features

- **Knowledge Maximizer** — 4 real-time metrics tracking cognitive alpha capture
- **Profit Counters** — 6 user-per counters returning ONLY maximum returns (never current)
- **Trade Panel** — Market/Limit orders, Max button, slippage protection, gas estimation
- **Order Book** — Live asks/bids with cumulative depth
- **Recent Trades** — Live feed with side, price, size, timestamp
- **Sovereign Ownership** — All rights reserved by Creator (see LICENSE)

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    VERCEL (UI Only)                     │
│  https://onlyplace-in-the-universe.vercel.app           │
└─────────────────────────┬───────────────────────────────┘
                          │ HTTPS/RPC
                          ▼
┌─────────────────────────────────────────────────────────┐
│              ETH CHAIN LAYER 4 MAINNET                  │
│  Go Node (localhost:8545) → Protocol Server (3000)     │
│  Chain ID: 10004 | JJ Protocol (ETH Law)               │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Local Development

```bash
# Start UI server (port 3001)
npm run start:ui

# Start full integrated stack (Go node + Protocol + UI)
npm run start:integrated
# Then in another terminal:
npm run start:ui
```

## 📜 License

**SOVEREIGN OWNERSHIP LICENSE** — All rights, title, and interest in this work are the exclusive property of the Creator by natural right of creation. No purchase, sale, or transfer can alter this ownership. See `LICENSE` file.

## 🔗 Links

- **Vercel:** https://fast-platinum-7q5wwz1.tmp.now
- **GitHub:** https://github.com/4v2b2c65py-arch-JJ/onlyplace-in-the-universe
- **Protocol:** JJ (ETH Law) — Layer 4/5 Hyper-scalability
- **Network:** ETH Chain Layer 4 Mainnet (Chain ID: 10004)

---

*The only place in the universe where knowledge compounds at maximum velocity and profits are measured only at their peak.*