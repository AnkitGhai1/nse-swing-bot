# Backtest report — 05 Dec 2026

**Decision:** Kept default rules — tuned rules did NOT pass: profitable after costs, profit factor > 1, edge/day beats defaults by 10%+, capital simulation agrees.

**Edge check:** passed (profitable on unseen data after costs).

History: ~6 years, 8 walk-forward folds (train on 2 years → test on the next 6 months the tuner never saw, then slide forward). Everything below is from the unseen test periods only.

## Trades you would actually have taken (unseen data, after 0.30% costs)

| Rules | Trades | Win rate | Avg/trade | Avg win / loss | Avg hold | Edge per day | Profit factor |
|---|---|---|---|---|---|---|---|
| Self-tuned | 177 | 39.0% | -0.117% | 6.9% / -4.6% | 12.4d | -0.0094% | 0.96 |
| Default | 153 | 46.4% | 0.491% | 5.68% / -4.01% | 10.6d | 0.0462% | 1.23 |

## Your capital, simulated (3 slots, live sizing rules, compounding, 3.8 years)

Median of 60 simulations with shuffled tie-breaks, plus the worst 10%.

| Rules | Typical result | Bad-luck result | CAGR | Max drawdown | Bad-luck drawdown | Trades taken |
|---|---|---|---|---|---|---|
| Self-tuned | ₹40,000 → ₹42,628 | ₹32,959 | 1.7% | 32.5% | 40.2% | 177 |
| Default | ₹40,000 → ₹44,704 | ₹38,859 | 3.3% | 15.2% | 21.8% | 154 |

## Do the upgrades help? (whole history, trades actually taken)

One switch changed at a time, everything else at defaults. Not walk-forward,
so read it as a sanity check, not proof.

| Variant | Trades | Win rate | Avg/trade | Edge per day | Profit factor |
|---|---|---|---|---|---|
| Default rules (all upgrades on) | 250 | 38.4% | -0.232% | -0.0238% | 0.91 |
| without market-regime filter | 453 | 39.7% | 0.207% | 0.0224% | 1.08 |
| without relative-strength filter | 246 | 34.1% | -0.483% | -0.0502% | 0.82 |
| without trailing stop | 250 | 38.4% | -0.232% | -0.0238% | 0.91 |
| without sector cap (3 per sector allowed) | 254 | 39.4% | 0.025% | 0.0025% | 1.01 |

## Adoption checks

- ✅ enough trades
- ❌ profitable after costs
- ❌ profit factor > 1
- ❌ edge/day beats defaults by 10%+
- ❌ capital simulation agrees

## Overfitting check

- Edge per day in training windows: 0.0433%
- Edge per day in the unseen windows right after: -0.0265%
- Retention: -61% (70%+ is healthy; under ~40% means the tuner is mostly fitting noise)
- Parameter changes between folds: 6 of 7 (frequent flipping = unstable, less trustworthy)

## Live parameters now in use

```json
{
  "min_score": 60,
  "rsi_low": 45,
  "rsi_high": 65,
  "vol_mult": 1.2,
  "near_high_pct": 0.97,
  "stop_atr": 1.5,
  "target_atr": 3.0,
  "trail_atr": 0.0,
  "max_hold_days": 22,
  "regime_filter": 1,
  "rs_filter": 1,
  "rs_lookback": 63
}
```

## Fold by fold

| Train | Test | Chosen params | Train edge/day | Test trades | Test avg/trade | Test win | Test edge/day | Default test edge/day |
|---|---|---|---|---|---|---|---|---|
| 2021-03..2023-03 | 2023-03..2023-08 | min_score=70, stop_atr=2.0, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=0 | 0.0266% | 27 | 1.892% | 55.6% | 0.1388% | 0.1882% |
| 2021-08..2023-08 | 2023-08..2024-02 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | -0.0255% | 30 | 1.721% | 46.7% | 0.1458% | -0.0336% |
| 2022-03..2024-02 | 2024-02..2024-08 | min_score=70, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=1 | 0.0519% | 26 | -0.899% | 38.5% | -0.0684% | -0.0213% |
| 2022-08..2024-08 | 2024-08..2025-02 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=1 | 0.1028% | 30 | -2.139% | 26.7% | -0.1844% | -0.3489% |
| 2023-02..2025-02 | 2025-02..2025-08 | min_score=50, stop_atr=1.5, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1265% | 15 | 0.853% | 46.7% | 0.0593% | 0.095% |
| 2023-08..2025-08 | 2025-08..2026-02 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0374% | 18 | 0.507% | 38.9% | 0.0399% | 0.2111% |
| 2024-02..2026-02 | 2026-02..2026-08 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | -0.0017% | 16 | -1.899% | 25.0% | -0.1566% | -0.0735% |
| 2024-08..2026-08 | 2026-08..2026-12 | min_score=50, stop_atr=2.0, target_atr=3.0, trail_atr=0.0, regime_filter=0, rs_filter=1 | 0.0283% | 15 | -1.829% | 26.7% | -0.1866% | None% |

## Caveats
- Survivorship bias: the stock list is today's large caps, which by definition survived. Real past results would have been somewhat worse.
- Fills assume you buy at the next open and your stop/target orders fill at their price; slippage on fast days can be worse.
- Past performance does not guarantee future results.

## Trend track (paper): 20/50 moving-average crossover

📈 **Trend track (20/50 crossover)** on unseen data since Feb 2023: 945 trades, win 38.7%, avg hold 42.8 days  
Edge vs NIFTY: +1.26%/month held (1st half +5.22%, 2nd half +0.31% per trade)  
₹40,000 → ₹92,845 typical (bad luck ₹74,852), max drawdown 13.6% · NIFTY 10.4%/yr  
✅ still holding up
