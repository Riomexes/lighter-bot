# lighter-bot 
"""
Lightweight Hyperliquid testnet bot (standalone, BTC only)
---------------------------------------------------------
- Timeframe: 5m
- Signal: fast EMA5 > slow EMA10 => BUY, fast < slow => SELL (no EMA55/HTF filters)
- Logic: BUY -> close short if any, then open long; SELL -> close long if any, then open short
- Size: fixed min_notional-friendly size derived from balance but floor at MIN_SZ_BTC
- Env vars (PowerShell):
    $env:HYPERLIQUID_PRIVATE_KEY="0x..."
    $env:HYPERLIQUID_ADDRESS="0x..."
    $env:HYPERLIQUID_DRY_RUN="0"   # 0 = send orders, 1 = log only
- Testnet enforced (mainnet kullanmaz)

Run:
    py -3 hyperliquid_ema_bot_testnet.py --once
    py -3 hyperliquid_ema_bot_testnet.py --interval 300  # 5m loop
"""

from __future__ import annotations

import argparse
import logging
import math
import os
import time
from datetime import datetime, timezone
from typing import Optional, Sequence, List

import eth_account
from hyperliquid.info import Info
from hyperliquid.exchange import Exchange
from hyperliquid.utils import constants

# --- settings ---
SYMBOL = "BTC"
FAST = 5
SLOW = 10
TIMEFRAME = "5m"
CANDLE_LIMIT = 200
LOOP_DEFAULT = 300  # seconds
MIN_SZ_BTC = 0.001  # floor to avoid min-size rejects

# disable proxies
for k in ["HTTP_PROXY", "HTTPS_PROXY", "ALL_PROXY", "http_proxy", "https_proxy", "all_proxy"]:
    os.environ.pop(k, None)
os.environ["NO_PROXY"] = "api.hyperliquid-testnet.xyz,localhost,127.0.0.1"


def ema(closes: Sequence[float], period: int) -> List[float]:
    k = 2 / (period + 1)
    out = [closes[0]]
    for c in closes[1:]:
        out.append(c * k + out[-1] * (1 - k))
    return out


def get_closes(info: Info, limit: int) -> list[float]:
    interval_ms = {"5m": 300_000}[TIMEFRAME]
    end = int(time.time() * 1000)
    start = end - interval_ms * limit
    candles = info.candles_snapshot(name=SYMBOL, interval=TIMEFRAME, startTime=start, endTime=end)
    return [float(c["c"]) for c in candles]


def setup_clients():
    base = constants.TESTNET_API_URL  # force testnet
    info = Info(base_url=base, skip_ws=True, spot_meta={"universe": [], "tokens": []})

    dry_run = os.getenv("HYPERLIQUID_DRY_RUN", "1") != "0"
    if dry_run:
        return info, None, dry_run

    pk = os.getenv("HYPERLIQUID_PRIVATE_KEY")
    addr = os.getenv("HYPERLIQUID_ADDRESS")
    if not pk or not addr:
        raise ValueError("Set HYPERLIQUID_PRIVATE_KEY and HYPERLIQUID_ADDRESS")
    account = eth_account.Account.from_key(pk)
    ex = Exchange(wallet=account, base_url=base, account_address=addr)
    return info, ex, dry_run


def calc_size(info: Info, ex: Exchange) -> float:
    state = info.user_state(ex.account_address)
    bal = float(state["marginSummary"]["accountValue"])
    price = float(info.all_mids()[SYMBOL])
    sz = math.floor((bal * 0.30 * 10 / price) * 1000) / 1000  # 30% equity, 10x, 3dp
    return max(sz, MIN_SZ_BTC)


def trade_once(info: Info, ex: Optional[Exchange], dry_run: bool):
    closes = get_closes(info, CANDLE_LIMIT)
    if len(closes) < SLOW + 2:
        logging.warning("Not enough candles")
        return
    f = ema(closes, FAST)
    s = ema(closes, SLOW)
    fast_now, slow_now = f[-1], s[-1]
    price = closes[-1]

    logging.info("price=%.4f fast=%.4f slow=%.4f", price, fast_now, slow_now)

    signal = "BUY" if fast_now > slow_now else "SELL"

    if dry_run:
        logging.info("%s signal (dry-run)", signal)
        return

    # Close opposite, open desired
    state = info.user_state(ex.account_address)
    pos = next((p["position"] for p in state.get("assetPositions", []) if p["position"]["coin"] == SYMBOL), None)
    has_long = pos and float(pos["szi"]) > 0
    has_short = pos and float(pos["szi"]) < 0

    sz = calc_size(info, ex)

    if signal == "BUY":
        if has_short:
            logging.info("[BTC] Closing short before long")
            logging.info("Close result: %s", ex.market_close(SYMBOL))
        logging.info("[BTC] Opening long sz=%s", sz)
        logging.info("Open result: %s", ex.market_open(SYMBOL, is_buy=True, sz=sz))
    else:
        if has_long:
            logging.info("[BTC] Closing long before short")
            logging.info("Close result: %s", ex.market_close(SYMBOL))
        logging.info("[BTC] Opening short sz=%s", sz)
        logging.info("Open result: %s", ex.market_open(SYMBOL, is_buy=False, sz=sz))


def main():
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s [%(levelname)s] %(message)s",
        handlers=[logging.FileHandler("bot_testnet.log"), logging.StreamHandler()],
    )
    parser = argparse.ArgumentParser()
    parser.add_argument("--interval", type=int, default=LOOP_DEFAULT, help="loop interval seconds")
    parser.add_argument("--once", action="store_true")
    args = parser.parse_args()

    info, ex, dry_run = setup_clients()
    logging.info("Testnet bot | symbol=%s | dry_run=%s", SYMBOL, dry_run)

    while True:
        trade_once(info, ex, dry_run)
        if args.once:
            break
        logging.info("Sleeping %s seconds...", args.interval)
        time.sleep(args.interval)


if __name__ == "__main__":
    main()
