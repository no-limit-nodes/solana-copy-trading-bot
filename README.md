<h1 align="center">Solana Copy Trading Bot: Mirror Any Wallet on PumpFun, PumpSwap, Raydium, Orca and Meteora</h1>

<p align="center">
  <b>Follow the wallets you choose and copy their buys and sells in real time, with proportional sells, your own stop loss and per-wallet PnL.</b><br>
  <sub>A Python copy trader with a pure copy engine, a paper trader, a Jupiter-routed live trader and offline replay, running on the <a href="https://nolimitnodes.com">NoLimitNodes</a> decoded PumpFun trade and DEX swap streams. Paper trading by default.</sub>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square"></a>
  <a href="#repo-layout"><img alt="Python" src="https://img.shields.io/badge/language-Python-3776AB?style=flat-square"></a>
  <a href="#venues-and-topics"><img alt="9 venues" src="https://img.shields.io/badge/venues-9-green?style=flat-square"></a>
  <a href="#quickstart-copy-a-wallet-in-paper-mode"><img alt="Paper trading by default" src="https://img.shields.io/badge/default-paper%20trading-orange?style=flat-square"></a>
  <a href="https://nolimitnodes.com"><img alt="Powered by NoLimitNodes" src="https://img.shields.io/badge/powered%20by-NoLimitNodes-FBDE00?style=flat-square&labelColor=000000"></a>
  <a href="#how-it-works"><img alt="gRPC TLS" src="https://img.shields.io/badge/transport-gRPC%2FTLS-brightgreen?style=flat-square"></a>
  <a href="https://solana.com"><img alt="Solana Mainnet" src="https://img.shields.io/badge/solana-mainnet-9945FF?style=flat-square"></a>
</p>

<p align="center">
  <a href="#quickstart-copy-a-wallet-in-paper-mode">Quickstart</a> ·
  <a href="#features">Features</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#copy-logic-signals-sizing-sells-and-exits">Copy logic</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#disclaimer">Disclaimer</a>
</p>

---

> [!WARNING]
> **Paper trading is the default. Nothing is signed or sent until you pass `--live`.**
> This software is for education and research. It is not financial advice. Copy trading memecoins can lose all of your funds, and copied wallets can dump on their copiers. If you trade live, use a **dedicated hot wallet** that holds only what you are willing to lose, and keep `--max-positions` and `--max-daily-loss` low.

## What this is

An open-source **Solana copy trading bot** written in Python. Give it the wallets you want to follow and it copies their buys and sells in real time. Sells are proportional, so if a wallet sells half its bag, you sell half of yours. It covers PumpFun bonding curves, PumpSwap, Raydium (AMM v4, CPMM, CLMM), Orca Whirlpools and Meteora (DLMM, DAMM, and pools on request).

Trades are detected from the [NoLimitNodes](https://nolimitnodes.com) decoded Solana gRPC streams, which already normalize PumpFun trades and DEX swaps into one shape (`trader`, `input_mint`, `output_mint`, amounts). The bot needs no wallet polling, transaction parsing or per-DEX decoders. In live mode, copies are routed with the Jupiter Swap API, signed locally and sent through your [NoLimitNodes Solana RPC](https://nolimitnodes.com/products/rpc-nodes).

**If you've been looking for any of these, you're in the right place:**

- An open-source **Solana copy trading bot** in Python
- A **PumpFun copy trading bot** that mirrors bonding-curve buys and sells
- A **wallet tracker that auto-copies trades** on PumpSwap, Raydium, Orca and Meteora
- A **smart money copy trader** with per-wallet PnL, so you know who is worth following
- **Proportional copy sells**: the bot sells the same share the target sold
- A **copy trading bot with stop loss**, take profit and max hold that apply even if the target holds
- **Copy trade sizing** by fixed SOL or a ratio of the target's size, with min and max
- A **paper trading copy bot** with offline replay of recorded events
- **Telegram alerts** for every copied trade and its PnL

## Who this is for

- **Solana trading bot developers** who want a working copy trader to read, fork and extend
- **Memecoin traders** who want to paper-test which wallets are profitable to follow after their own entry delay
- **Strategy researchers** who want a network-free copy engine they can drive from recorded JSONL events
- **Developers learning NoLimitNodes streams** who want one normalized `Swap` schema across several DEXes

## Quickstart: copy a wallet in paper mode

### Step 1. Get an API key

Register at **[app.nolimitnodes.com/register](https://app.nolimitnodes.com/register)**. You get a 5-day free Pro trial, no credit card required. Copy your API key from the dashboard.

### Step 2. Clone, install and paper-copy

```bash
git clone https://github.com/no-limit-nodes/solana-copy-trading-bot.git
cd solana-copy-trading-bot
python -m pip install -r requirements.txt

export NLN_API_KEY=sk_live_...     # https://app.nolimitnodes.com/register
python run_copytrader.py --wallets <WALLET_TO_COPY>:alpha
```

More paper-mode examples from `run_copytrader.py`:

```bash
# paper-copy two wallets with 0.05 SOL per buy
python run_copytrader.py --wallets WALLET1:alpha,WALLET2:beta

# size each copy at 10% of the target's buy, between 0.02 and 0.3 SOL
python run_copytrader.py --wallets-file wallets.txt --copy-ratio 0.1 --min-buy 0.02 --max-buy 0.3
```

### Try it offline (no API key)

```bash
python run_copytrader.py --replay examples/sample-events.jsonl --wallets-file examples/wallets.txt --stop-loss 30
```

Output (timestamps vary):

```text
[13:06:01] 🟢 PAPER COPY BUY Toke…pump 0.0500 SOL: alpha bought 1.500 SOL on pumpfun
https://dexscreener.com/solana/TokenXxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxpump
[13:06:01] 💰 PAPER COPY SELL Toke…pump (50% of position) +0.0210 SOL (+84.6%): alpha sold 50% on pumpfun
[13:06:01] 💰 PAPER COPY SELL Toke…pump +0.0204 SOL (+81.1%): alpha sold 100% on pumpfun
[13:06:01] 🟢 PAPER COPY BUY Toke…pump 0.0500 SOL: beta bought 3.000 SOL on pumpswap
https://dexscreener.com/solana/TokenYyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyypump
[13:06:01] 🔴 PAPER COPY SELL Toke…pump -0.0159 SOL (-31.8%): stop loss -31%
{
  "signals": 5,
  "sells": 3,
  "realized_pnl_sol": 0.025501,
  "open_positions": 0,
  "by_wallet": {
    "alpha": { "sells": 2, "pnl_sol": 0.041404 },
    "beta": { "sells": 1, "pnl_sol": -0.015904 }
  }
}
```

The `by_wallet` block is the per-wallet PnL summary. It prints on exit in live and paper mode too.

### Copy trades for real

Use a **dedicated hot wallet** that holds only what you are willing to lose.

```bash
export NLN_RPC_URL=https://...                   # your NoLimitNodes RPC URL
export SOLANA_KEYPAIR_PATH=~/.config/solana/copy.json
# optional: export JUPITER_API_KEY=...           # https://developers.jup.ag/portal

python run_copytrader.py --live --wallets-file wallets.txt \
  --copy-ratio 0.05 --min-buy 0.02 --max-buy 0.2 --max-positions 3 --max-daily-loss 0.5
```

In live mode the bot checks your wallet balance at startup and exits if it is too low to copy a trade (below the smaller of `--buy-sol` and `--min-buy`, plus 0.01 SOL).

### Wallet list format

`--wallets` takes comma-separated `ADDRESS` or `ADDRESS:label`. `--wallets-file` takes one wallet per line with an optional label, and `#` starts a comment (see [`examples/wallets.txt`](examples/wallets.txt)):

```text
# ADDRESS [label]
<WALLET_ADDRESS_1> alpha
<WALLET_ADDRESS_2> beta
```

Addresses must be 32 to 44 characters. Both options can be used together.

## Features

| Feature | What it does | Flag |
|---|---|---|
| Multi-wallet copy | Follow any number of wallets, with labels | `--wallets ADDR:alpha,ADDR2:beta`, `--wallets-file` |
| Multi-DEX | PumpFun, PumpSwap, Raydium AMM v4/CPMM/CLMM, Orca Whirlpool, Meteora DLMM/DAMM/pools | `--venues pumpfun,pumpswap,...` |
| Position sizing | Fixed SOL per copy, or a ratio of the target's size with min and max | `--buy-sol 0.05`, `--copy-ratio 0.1 --min-buy 0.02 --max-buy 0.3` |
| Proportional sells | Sell the same share of your position that the target sold | on by default, `--no-copy-sells` |
| Noise filters | Skip dust buys, stale signals, blocked mints and non-SOL routes | `--min-target-sol 0.1 --max-signal-age 20 --block-mints ...` |
| Your own exits | Stop loss, take profit and max hold that apply even if the target holds | `--stop-loss 50 --take-profit 200 --max-hold 3600` |
| Risk caps | Max open positions and a daily realized-loss cap | `--max-positions 5 --max-daily-loss 1` |
| Per-wallet PnL | Realized PnL by copied wallet | printed on exit |
| Paper trading and replay | Simulated fills at the last traded price, or offline replay | default, `--replay` |
| Telegram alerts | Posts every copy and its PnL | `--telegram` |

## Configuration

Every flag with an env name below falls back to that environment variable (see [`.env.example`](.env.example)). The bot reads the process environment and does not load `.env` by itself, so `export` the values or use an `EnvironmentFile` (see [Running 24/7](#running-247)).

| Flag | Env | Default | Meaning |
|---|---|---|---|
| `--wallets` | `COPY_WALLETS` | none | Comma-separated `ADDRESS` or `ADDRESS:label` |
| `--wallets-file` | `COPY_WALLETS_FILE` | none | File of `ADDRESS [label]` lines |
| `--venues` | `VENUES` | all except `meteora_pools` | Comma-separated streams to watch (see [venues](#venues-and-topics)) |
| `--buy-sol` | `BUY_SOL` | `0.05` | Fixed SOL per copied buy |
| `--copy-ratio` | `COPY_RATIO` | `0` | If set, copy size is the target's SOL times this ratio |
| `--min-buy` / `--max-buy` | `MIN_BUY_SOL` / `MAX_BUY_SOL` | `0.01` / `0.5` | Clamp for ratio sizing (max also caps fixed size) |
| `--min-target-sol` | `MIN_TARGET_SOL` | `0.1` | Ignore target buys smaller than this |
| `--no-copy-sells` | | off | Copy buys only, and exit with your own rules |
| `--allow-add` | | off | Copy repeat buys into a token you already hold |
| `--max-positions` | `MAX_POSITIONS` | `5` | Open plus pending positions |
| `--stop-loss` | `STOP_LOSS_PCT` | `50` | Percent loss that triggers a sell (0 = off) |
| `--take-profit` | `TAKE_PROFIT_PCT` | `0` | Percent gain that triggers a sell (0 = off) |
| `--max-hold` | `MAX_HOLD_S` | `0` | Seconds before a forced exit (0 = off) |
| `--max-signal-age` | `MAX_SIGNAL_AGE_S` | `20` | Skip target trades older than this (PumpFun events carry a timestamp, 0 = off) |
| `--block-mints` | `BLOCKED_MINTS` | none | Comma-separated tokens never to buy |
| `--max-daily-loss` | `MAX_DAILY_LOSS_SOL` | `1.0` | Stop opening positions after this realized loss (UTC day) |
| `--live` | | off | Sign and send real transactions |
| `--slippage-bps` | `SLIPPAGE_BPS` | `1000` | Max slippage for live swaps |
| `--priority` | `PRIORITY` | `high` | Priority fee level: `medium`, `high`, `veryHigh` or `0`–`10000` |
| `--paper-cost-bps` | `PAPER_COST_BPS` | `150` | Paper mode fees plus slippage charged per side |
| `--telegram` | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | off | Telegram alerts |
| `--json` | | off | Print events as JSON lines |
| `--quiet` | | off | Do not print events to the console |
| `--replay FILE` | | none | Replay a JSONL file of `{"topic": ..., "event": ...}` records offline |
| `-v`, `--verbose` | | off | Debug logging |

### Environment variables

| Variable | Needed for | Notes |
|---|---|---|
| `NLN_API_KEY` | Streaming (not replay) | From [app.nolimitnodes.com/register](https://app.nolimitnodes.com/register) |
| `NLN_STREAM_ENDPOINT` | Optional | Defaults to `stream-1.nln.clr3.org:443` |
| `NLN_STREAM_INSECURE` | Testing only | Set to `1` only for a local plaintext test server |
| `NLN_RPC_URL` | `--live` | Your NoLimitNodes Solana RPC URL |
| `SOLANA_KEYPAIR_PATH` or `SOLANA_PRIVATE_KEY` | `--live` | A solana-keygen JSON keypair file, or a base58 secret key |
| `JUPITER_API_KEY` | Optional | A free key from [developers.jup.ag/portal](https://developers.jup.ag/portal) raises rate limits |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | `--telegram` | Telegram sends at most one message per second and honors `retry_after` |

### Venues and topics

| Venue flag | Topic | Schema |
|---|---|---|
| `pumpfun` | `prod.rpc.solana.pumpfun.trade` | `TradeEntry` (`user`, `mint`, `sol_amount`, `token_amount`, `ix_name`) |
| `pumpswap` | `prod.mat.solana.program.swaps.pumpswap` | `Swap` |
| `raydium_amm_v4`, `raydium_cpmm`, `raydium_clmm` | `prod.mat.solana.program.swaps.raydium_*` | `Swap` |
| `orca_whirlpool` | `prod.mat.solana.program.swaps.orca_whirlpool` | `Swap` |
| `meteora_dlmm`, `meteora_damm`, `meteora_pools` | `prod.mat.solana.program.swaps.meteora_*` | `Swap` |

`meteora_pools` is off by default. `Swap` events share one schema across DEXes: `trader`, `input_mint`, `output_mint`, `input_amount` and `output_amount`. Watching fewer venues lowers bandwidth, because every swap on a subscribed DEX is streamed, not only your targets' swaps.

## Copy logic: signals, sizing, sells and exits

The full detail is in [`docs/guide.md`](docs/guide.md).

### How a trade is classified

| Event | Rule | Result |
|---|---|---|
| PumpFun trade | `ix_name` starts with `buy` / `sell` | buy / sell of `mint` |
| Swap | `input_mint` is wSOL, `output_mint` is a token | buy of `output_mint`, SOL = `input_amount` |
| Swap | `output_mint` is wSOL, `input_mint` is a token | sell of `input_mint`, SOL = `output_amount` |
| Swap | USDC/USDT on either side, token-to-token, or a missing mint | ignored |

The `direction` field on `Swap` is optional, so the bot uses the mints instead. The same transaction can appear on more than one topic, so each signature is copied at most once.

### Copy size

```text
fixed:  size = min(--buy-sol, --max-buy)
ratio:  size = clamp(target_sol × --copy-ratio, --min-buy, --max-buy)     (when --copy-ratio > 0)
```

A target buy below `--min-target-sol` is ignored. Each token is bought once per position unless `--allow-add` is set, in which case repeat buys average into the position.

### Proportional sells

For each `(target wallet, mint)` the engine tracks the tokens it has seen the target buy since the bot started. When the target sells:

```text
fraction = tokens_sold / tokens_held_before_this_sell
fraction ≥ 0.95  →  sell 100%
never saw a buy   →  sell 100%
```

The bot sells that fraction of its own balance. Realized PnL for a partial sell is the SOL received minus the same share of the position's cost basis. Only the wallet that opened a position can trigger its copied sells.

### Your own exits

Every trade on a held token, by any wallet, updates its price. The bot checks your rules on each update and once a second:

- **Stop loss:** `--stop-loss` (default 50%). It protects you when a target never sells, or sells in a way the bot cannot see, such as a transfer to another wallet.
- **Take profit:** `--take-profit` (off by default)
- **Max hold:** `--max-hold` seconds (off by default)

If a sell fails, the next price update or tick retries it. If the wallet holds none of the token, the position is dropped.

### Risk limits

- `--max-positions` counts open positions **and** buys in flight.
- `--max-daily-loss` stops new copies after the realized loss for the current UTC day reaches the cap. Exits keep running.
- `--max-signal-age` skips PumpFun trades whose timestamp is older than N seconds, for example after a reconnect.
- `--block-mints` never buys listed tokens.

## Live trade execution

Each copy calls Jupiter Swap API V2 `GET /build` with `taker` set to your wallet. The bot compiles the returned instructions and lookup tables into a v0 transaction with a fresh blockhash from NLN RPC, signs it locally with `solders`, and sends it with `sendTransaction` through your NLN endpoint. It then confirms with `getSignatureStatuses` and reads the actual SOL change from `getTransaction`. Sells use the wallet's real token balance across SPL Token and Token-2022 accounts. Your private key never leaves the process.

### Reducing copy latency

- **Host location:** run in the same region as your NLN stream and RPC endpoints. NLN plans include VPS credit.
- **Fewer venues:** watch only the DEXes your targets use (`--venues pumpfun,pumpswap`). This cuts stream volume and queueing.
- **Priority fees:** set `--priority veryHigh` for crowded tokens. The [Solana priority fee API](https://github.com/no-limit-nodes/solana-priority-fee-api) shows what landed PumpFun transactions paid.
- **Earlier signals:** NoLimitNodes [Shredstream](https://nolimitnodes.com/products/shredstream) delivers transactions from shreds before the block is confirmed, which is the next step past the decoded stream.

## Running 24/7

```ini
[Unit]
Description=Solana copy trading bot
After=network-online.target

[Service]
WorkingDirectory=/opt/solana-copy-trading-bot
EnvironmentFile=/opt/solana-copy-trading-bot/.env
ExecStart=/opt/solana-copy-trading-bot/.venv/bin/python run_copytrader.py --telegram
Restart=always
RestartSec=5
RestartPreventExitStatus=2

[Install]
WantedBy=multi-user.target
```

The process exits with code 2 when NLN rejects the API key, so systemd does not restart it in a loop. **Positions and target holdings live in memory.** After a restart the bot does not know about earlier buys, so check your wallet and close leftovers manually.

## Use cases

### Trading

- **Mirror a known wallet** on PumpFun and PumpSwap with small fixed sizes.
- **Scale copies to the target** with `--copy-ratio 0.05` so a whale's 10 SOL buy becomes your 0.5 SOL buy, clamped by `--min-buy` and `--max-buy`.
- **Copy entries only** with `--no-copy-sells` and manage exits with `--stop-loss`, `--take-profit` and `--max-hold`.

### Research

- **Shortlist wallets worth following** by paper-copying several candidates for a few days and reading the per-wallet PnL summary.
- **Measure the cost of your entry delay** by running `--json` in paper mode and comparing your fills to the target's.
- **Test engine changes offline** with `--replay` and the unit tests.

## How it works

```text
NoLimitNodes gRPC (stream-1.nln.clr3.org:443)
  ├─ prod.rpc.solana.pumpfun.trade
  ├─ prod.mat.solana.program.swaps.pumpswap
  ├─ prod.mat.solana.program.swaps.raydium_amm_v4 / raydium_cpmm / raydium_clmm
  ├─ prod.mat.solana.program.swaps.orca_whirlpool
  └─ prod.mat.solana.program.swaps.meteora_dlmm / meteora_damm
        │
        ▼  normalize → Trade(wallet, mint, side, SOL, tokens)
  CopyEngine: target filter, sizing, proportional sells, exits, risk caps
        │
        ▼
  Executor ─┬─ PaperTrader (default)
            └─ LiveTrader: Jupiter /build → sign locally → NLN RPC
```

- **Buys:** a target swaps SOL or wSOL for a token. The bot buys that token with the configured size.
- **Sells:** a target swaps a token back to SOL. The bot sells `tokens_sold / tokens_the_target_held` of its own position. If the bot never saw the target buy, it sells the whole position.
- **Prices:** every trade on a held token, by any wallet, updates the price used for stop loss and take profit.
- **Orders** run on a background thread with sells ahead of buys, so the stream is never blocked.

## Repo layout

```
.
├── run_copytrader.py          # command-line entry point, wallet parsing, executor and replay
├── copytrader.py              # trade normalization and copy engine (no network I/O)
├── trader.py                  # PaperTrader and LiveTrader (Jupiter Swap API V2 + NoLimitNodes RPC)
├── nln_stream.py              # NoLimitNodes gRPC client with reconnect and multi-topic fan-in
├── notify.py                  # console, JSON and Telegram output
├── docs/
│   └── guide.md               # signals, sizing math, latency and deployment
├── examples/
│   ├── sample-events.jsonl    # recorded-shape events for offline replay
│   └── wallets.txt            # sample wallet list
├── tests/
│   ├── test_copytrader.py     # normalization, copy logic and replay tests
│   └── test_trader.py         # paper and live-transaction assembly tests
├── requirements.txt           # grpcio, grpcio-tools, solders
├── .env.example
├── LICENSE                    # MIT
└── README.md
```

Run the tests with `python -m unittest discover -s tests`.

## FAQ

<details>
<summary><b>How do I copy trade a Solana wallet?</b></summary>

Install the bot, set `NLN_API_KEY`, and run `python run_copytrader.py --wallets <ADDRESS>`. It paper-trades by default, so you can watch what it would have done without risking SOL. When you are happy with the results, add `NLN_RPC_URL`, a keypair from a dedicated hot wallet, and the `--live` flag.
</details>

<details>
<summary><b>What is the fastest Solana copy trading setup?</b></summary>

Latency comes from seeing the target's trade, building your swap and landing it. This bot sees trades from a gRPC push stream instead of polling `getSignaturesForAddress`, builds the swap in one Jupiter `/build` request, and sends it through NoLimitNodes RPC with a priority fee. Hosting in your NLN endpoint's region removes most remaining network delay.
</details>

<details>
<summary><b>Will I get the same price as the wallet I copy?</b></summary>

No. You always buy after the target, usually a few slots later. On thin PumpFun curves the target's own buy moves the price, so a copy of a large buy can fill noticeably higher. Use `--copy-ratio` to keep your size small, `--slippage-bps` to cap the damage, and `--min-target-sol` to skip trades too small to matter.
</details>

<details>
<summary><b>How do I find Solana wallets worth copying?</b></summary>

Look for consistent realized profit over many trades, not one big win. The NoLimitNodes `prod.rpc.solana.pumpfun.trade` stream includes every PumpFun buy and sell with its wallet, so you can score wallets yourself, or watch candidates with the PumpFun alert bot's `--watch` option. Then paper-copy several and keep the ones the per-wallet PnL favors.
</details>

<details>
<summary><b>Does the copy trading bot copy sells as well as buys?</b></summary>

Yes, proportionally. If a target sells 30% of the tokens the bot saw them buy, the bot sells 30% of its position. When the target sells 95% or more, or the bot never saw the buy, it exits fully. Use `--no-copy-sells` to manage exits yourself with `--stop-loss`, `--take-profit` and `--max-hold`.
</details>

<details>
<summary><b>Can it copy trades made through Jupiter or other aggregators?</b></summary>

Usually, yes. When a target swaps through Jupiter, the swap still runs on an underlying pool such as Raydium, Orca, Meteora or PumpSwap, and that pool's swap event appears on the matching NLN topic. Only SOL-quoted trades are copied. Token-to-token and USDC or USDT routes are ignored, so some aggregator routes will be skipped.
</details>

<details>
<summary><b>Is it safe to run a copy trading bot?</b></summary>

Only with care. Use a separate wallet that holds a small balance, keep `--max-positions` and `--max-daily-loss` low, and start in paper mode, which is the default. Copied wallets can dump on their copiers, memecoins can go to zero in minutes, and a restart forgets open positions. Nothing here is financial advice.
</details>

## Learn more on NoLimitNodes Academy

- [Solana AMM pool types: Raydium, Orca, Meteora, PumpSwap](https://nolimitnodes.com/academy/solana-amm-pool-types-raydium-orca-meteora-pumpswap): the pool programs behind each `--venues` option.
- [Send Solana transactions that land](https://nolimitnodes.com/academy/send-solana-transactions-that-land): priority fees and confirmation, which decide how close your copy lands to the target's.
- [Ways to get real-time Solana data, compared](https://nolimitnodes.com/academy/ways-to-get-real-time-solana-data-compared): why a push stream beats polling `getSignaturesForAddress` for copy signals.
- [NoLimitNodes Academy](https://nolimitnodes.com/academy): all walkthroughs, comparisons and workbooks.

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/no-limit-nodes/solana-copy-trading-bot). Run `python -m unittest discover -s tests` and a `--replay` pass before opening a PR.

## License

Released under the [MIT License](LICENSE).

## Related resources

- [PumpFun sniper bot](https://github.com/no-limit-nodes/pumpfun-sniper-bot): buy new pump.fun launches with momentum filters and automatic exits
- [PumpFun Telegram alert bot](https://github.com/no-limit-nodes/pumpfun-telegram-alert-bot): launch, graduation, whale and wallet-watch alerts
- [Solana priority fee API](https://github.com/no-limit-nodes/solana-priority-fee-api): compute-unit price from landed PumpFun transactions
- [Solana streaming reference](https://github.com/no-limit-nodes/solana-programs-data-streaming-reference): every NLN topic with clients in 7 languages
- [Every Solana program decoded](https://github.com/no-limit-nodes/every-solana-program-decoded): 1,074 streams across 37 programs
- [NoLimitNodes Solana RPC nodes](https://nolimitnodes.com/products/rpc-nodes)
- [NoLimitNodes Shredstream](https://nolimitnodes.com/products/shredstream)
- [All DEX swaps topic docs](https://nolimitnodes.com/docs/api-reference/enhanced-streams/topics/all-dex-swaps)
- [PumpFun trades topic docs](https://nolimitnodes.com/docs/api-reference/enhanced-streams/topics/pumpfun-trades)
- [Custom Solana copy trading bot development](https://nolimitnodes.com/custom-development/solana-copy-trading-bot-development)
- [Blog: monitor SOL and SPL token transfers for Solana wallets](https://nolimitnodes.com/blog/monitor-sol-spl-token-transfers-solana-wallets)
- [Jupiter developer docs](https://dev.jup.ag)
- [Solana transaction fees](https://solana.com/docs/core/fees)

## Disclaimer

This software is provided for education and research. It is not financial advice. Copy trading memecoins can lose all of your funds. Paper trading is the default, and nothing is signed or sent until you pass `--live`. You are responsible for your keys, your trades and complying with the laws where you live.

---

<p align="center">
  <b>Ready to copy Solana wallets from a decoded gRPC stream?</b><br>
  <a href="https://app.nolimitnodes.com/register">Register, get a 5-day free Pro trial, grab your API key →</a>
</p>
