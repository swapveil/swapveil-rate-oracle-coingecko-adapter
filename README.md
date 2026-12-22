# SwapVeil Live Crypto Rate Oracle Adapter

60-second cached spot rate consumer and USD conversion helper for 14+ cryptocurrencies.

- **Live Swap Terminal:** [https://swapveil.com](https://swapveil.com)
- **Private Send Relay:** [https://swapveil.com/private-send](https://swapveil.com/private-send)
- **SEO Guides & Technical Docs:** [https://swapveil.com/blog](https://swapveil.com/blog)
- **Order Tracker:** [https://swapveil.com/txs](https://swapveil.com/txs)
- **Category:** `core` | **Region:** Global (English)

## Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Endpoint** | GET /api/rates (60s TTL cache + resilient fallback) |
| **Precision** | 8-decimal output calculation for BTC/XMR |
| **Spread Transparency** | All-in quote before deposit address allocation |
| **Zero Auth** | Public unauthenticated read endpoint |
| **Primary Quote Pair** | `BTC` -> `ETH` |
| **API Base URL** | `https://swapveil.com/api` |

---

## Quick Start (cURL)

### 1. Fetch Live Market Rates
```bash
curl -s "https://swapveil.com/api/rates" | jq .
```

### 2. Create a Non-Custodial Swap Order (`BTC` -> `ETH`)
```bash
curl -s -X POST "https://swapveil.com/api/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "sendCoinId": "btc",
    "getCoinId": "eth",
    "sendAmount": 0.1,
    "destAddress": "YOUR_ETH_RECEIVING_ADDRESS"
  }'
```

### 3. Sample JSON Response
```json
{
  "order": {
    "id": "SV-7K9M-2P4X",
    "sendCoinId": "btc",
    "getCoinId": "eth",
    "sendAmount": 0.1,
    "expectedGetAmount": 1.428571,
    "depositAddress": "allocated-watch-only-deposit-address",
    "status": "awaiting_deposit",
    "confirmations": 0,
    "requiredConfirmations": 2,
    "expiresAt": "2026-12-22T20:45:00.000Z"
  }
}
```

### 4. Poll On-Chain Confirmation Status
```bash
curl -s "https://swapveil.com/api/swaps/SV-7K9M-2P4X"
```

---

## Node.js Integration (`index.js`)

```bash
node index.js
```

```javascript
import { getRates, createSwap, getSwapStatus } from "./index.js";

const rates = await getRates();
console.log("Live BTC USD price:", rates.prices["btc"]);

// Replace destAddress with your own ETH wallet before executing
// const order = await createSwap({
//   sendCoinId: "btc",
//   getCoinId: "eth",
//   sendAmount: 0.1,
//   destAddress: "YOUR_ETH_ADDRESS"
// });
```

## Python Integration (`client.py`)

```bash
python3 client.py
```

```python
from client import SwapVeilClient

client = SwapVeilClient("https://swapveil.com")
rates = client.get_rates()
print("Rates source:", rates.get("source"))
```

---

## Links & Resources

- **Swap Crypto Instantly (No KYC):** [https://swapveil.com/?from=btc&to=eth](https://swapveil.com/?from=btc&to=eth)
- **Buy Crypto Desk:** [https://swapveil.com/buy-crypto](https://swapveil.com/buy-crypto)
- **GitHub Organization:** [https://github.com/swapveil](https://github.com/swapveil)

## License

MIT License — see [LICENSE](./LICENSE).
