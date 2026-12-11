<p align="center"><img src="banner.jpg" alt="Stockfoil: four clerks propose, the stick decides"></p>

<h3 align="center">An index vault on Robinhood Chain. Four AI clerks argue over the weights; the contract enforces every limit and notches every rebalance on chain.</h3>

<p align="center">
  <a href="https://stockfoil.org">stockfoil.org</a> ·
  <a href="https://stockfoil.org/app.html">Counting house</a> ·
  <a href="https://www.npmjs.com/package/stockfoil-mcp">stockfoil-mcp</a> ·
  <a href="https://x.com/stockfoil">X @stockfoil</a> ·
  United States
</p>

---

**Stockfoil Index** holds a basket of tokenized US stocks, a T-bill sleeve and cash in an ERC-4626 vault. Four agents run it, and only one of them holds a key:

| Clerk | Role | What it can't do |
|---|---|---|
| **Almanac** | Macro: CPI, rates, the Fed, filings | Trade. It has no key |
| **Measurer** | Quant: Chainlink prices, volatility, pool depth | Use a price older than its limit |
| **Steward** | Portfolio manager: proposes target weights | Send funds anywhere, or set its own price floor |
| **Warden** | Risk: approve, trim to fit, or hold | Loosen a limit. It is code, not a model |

The vault checks every limit again after the trades, and reverts the whole rebalance on any breach: no stock above 15%, at most 5% of NAV sold per day, every fill within 1% of Chainlink, NAV drop at most 1.5%, cash at least 2%, no stale price. Each rebalance stores the hash of the clerks' reasoning in `DecisionRegistry`.

### Where it stands

- Contracts written, 21 Foundry tests pass
- MCP server on npm, **[stockfoil-mcp](https://www.npmjs.com/package/stockfoil-mcp)**: read the index, simulate a personal sub-index, run the clerks' review, build unsigned deposits.
  `claude mcp add stockfoil -- npx -y stockfoil-mcp`
- Live agents on the Claude API, with real FRED and market data
- **Not deployed and not audited.** The site's numbers are a labelled simulation. Nothing here is an offer or investment advice; stock tokens on Robinhood Chain aren't available in every country.

### Logo

| | File |
|---|---|
| <img src="stockfoil-logo.jpg" width="72"> | `stockfoil-logo.jpg` (1000×1000) |
| <img src="stockfoil-mark-black.png" width="72"> | `stockfoil-mark-black.png` (1024×1024, transparent) |
| <img src="stockfoil-mark-gold.png" width="72"> | `stockfoil-mark-gold.png` (1024×1024, transparent) |
| | `stockfoil-mark.svg` (vector) |
