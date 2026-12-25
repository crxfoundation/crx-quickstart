---
title: "API Quickstart"
navTitle: "API Quickstart"
description: "Request quotes, trade and read your book on CRX."
order: 7
group: "Quotes"
mode: tutorial
---

```crx-walkthrough
getting-started
```

```crx-copy-script
```

To complete your first trade easily in a few minutes, install the SDK, replace /path/to/wallet.key with the path to your key file, and copy and paste the full Quickstart script. The script will deposit 100 USDC to the CRX Margin account, request a quote, accept it, and print the command that withdraws 50 USDC. For step-by-step instructions, see below.

## Set up

Install the SDK on Python 3.10 or later, then create a client.

```bash
pip install "git+https://github.com/crxfoundation/crx-python@v0.3.17"
```

```bash
echo 'CRX_WALLET_PK_FILE=/path/to/wallet.key' >> .env
chmod 600 /path/to/wallet.key
```

```python
import crx
from datetime import datetime, timedelta, timezone

# Reads CRX_WALLET_PK_FILE (or CRX_WALLET_PK).
# crx.Client(network="mainnet", allow_mainnet=True)
c = crx.Client(network="mainnet", allow_mainnet=True)
```

```crx-step-done
Client ready.
[Deposit](#deposit)
```

## Deposit

Deposit USDC from the account wallet as collateral; it counts in free collateral once CRX validates it. The script first prints the settlement time of the trade, and stops before the deposit when the pair has none. If no quote arrives or the quote is refused after the deposit, request it again with `c.quote()`, or withdraw the deposit with `c.withdraw()` after the next hourly check. Do not run the full script again: it makes a new deposit.

```python
# c.market(pair)
try:
    market = c.market("USD/MXN")
except crx.CrxError as e:
    raise SystemExit(f"No deposit was made: {e}")
settles = market.next_valid_end(2 * 60 * 60)  # the next time that settles, 2 hours ahead or later
latest = datetime.now(timezone.utc) + timedelta(seconds=market.max_tenor_s or 0)
if market.paused or settles > latest:
    raise SystemExit("No deposit was made: USD/MXN has no settlement time open to a new trade.")
print(f"Settlement time: {settles:%Y-%m-%d %H:%M} UTC")

# c.deposit(amount)
d = c.deposit(100)  # returns once CRX validates the deposit
print("Validated" if d.counted else d.status, c.balance().free)
```

```output
Settlement time: 2026-12-28 17:00 UTC
Validated 100.000000
```

```crx-step-done
Deposit validated.
[Request a quote](#request-a-quote)
```

## Request a quote

Request a quote by setting the trade parameters: pair, side, notional and settlement date.

```python
# c.quote(pair="USD/MXN" | "USD/BRL" | "USD/PHP" | "USD/INR" | "BTC/USD" | "EUR/USD", side="buy" | "sell", notional=USD 100 to 10_000_000 | BTC or EUR in c.markets() limits, settles=aware datetime | "YYYY-MM-DDTHH:MMZ" | Unix seconds)
q = c.quote("USD/MXN", "buy", 100, settles=settles)
print(q.pair, q.side, q.notional, q.rate, q.settles_at, q.closes_at)
```

```crx-step-done
Quote received.
[Accept or reject](#accept-or-reject)
```

## Accept or reject

Accept the quote if the rate suits you, else reject it; rejecting is optional, as a quote with no answer ends at `q.closes_at`.

```python
# c.accept(quote) · c.reject(quote)
if q.rate <= 19.5:  # the most MXN you pay for 1 USD
    t = c.accept(q)  # returns once the trade is open or refused
    print(t.status)
else:
    c.reject(q)
```

```crx-step-done
Quote answered.
[View positions](#view-positions)
```

## View positions

Read each open position with its entry price, its settlement time and its unrealized profit and loss in USDC.

```python
# c.positions()
for p in c.positions():
    print(p.pair, p.side, p.notional, p.entry_price,
          p.settles_at, p.unrealized_pnl)
```

```crx-step-done
Positions read.
[Withdraw](#withdraw)
```

## Withdraw

Withdraw free collateral to the account wallet; withdrawal approval time is 60 minutes. A new deposit can be withdrawn after the next hourly check, so the script prints the command to run then. Run it in the same folder. If it is refused because the deposit has not settled, run it again after the following check.

```python
# c.withdraw(amount=None)
# A new deposit can be withdrawn after the next hourly check. withdraw() withdraws all free collateral.
print(f"To withdraw 50 USDC, run this after {c.next_check():%Y-%m-%d %H:%M} UTC:")
print("""python -c 'import crx; print(crx.Client(network="mainnet", allow_mainnet=True).withdraw(50).status)'""")
```

```crx-trade-complete
[Deposit](#deposit)
[Withdraw excess collateral](#withdraw)
[Request and accept a trade](#request-a-quote)
[View positions](#view-positions)
```
