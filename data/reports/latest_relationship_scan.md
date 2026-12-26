# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T02:37:31.376695+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `news_risk_high->unknown_1h` score `9.0372` n `54` status `ready` deltaP `-0.4047` edge `0.7834` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.559` n `42` status `ready` deltaP `20.9713` edge `0.2292` maxDD `-3.461`
- `news_risk_high->crypto_major_4h` score `3.4654` n `42` status `ready` deltaP `21.7698` edge `0.2278` maxDD `-4.0651`
- `news_risk_high->metal_4h` score `1.5153` n `42` status `ready` deltaP `22.6844` edge `0.0053` maxDD `-0.0873`
- `news_risk_high->crypto_alt_1h` score `1.3286` n `54` status `ready` deltaP `12.5139` edge `0.0777` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `1.2332` n `42` status `ready` deltaP `17.2982` edge `0.0262` maxDD `-0.434`
- `news_risk_high->fx_1h` score `1.0119` n `54` status `ready` deltaP `16.1621` edge `0.0024` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6263` n `42` status `ready` deltaP `20.4196` edge `0.0021` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3606` n `139` status `ready` deltaP `11.931` edge `0.0583` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.3203` n `54` status `ready` deltaP `9.969` edge `-0.0018` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `-0.1868` n `54` status `ready` deltaP `3.6095` edge `0.0232` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.333` n `139` status `ready` deltaP `4.56` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4314` n `139` status `ready` deltaP `10.2303` edge `0.0286` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4444` n `139` status `ready` deltaP `2.1852` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5717` n `139` status `ready` deltaP `8.8535` edge `-0.0014` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9228` n `139` status `ready` deltaP `-2.8657` edge `0.0085` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9908` n `139` status `ready` deltaP `-0.2687` edge `0.0081` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.052` n `139` status `ready` deltaP `-2.7636` edge `-0.0099` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.348` n `54` status `ready` deltaP `-12.2699` edge `-0.003` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
