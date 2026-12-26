# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T02:52:33.640487+00:00`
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

- `news_risk_high->unknown_1h` score `8.1821` n `55` status `ready` deltaP `-0.2177` edge `0.7109` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.6793` n `43` status `ready` deltaP `21.6357` edge `0.2348` maxDD `-3.461`
- `news_risk_high->crypto_major_4h` score `2.9202` n `43` status `ready` deltaP `20.1503` edge `0.2059` maxDD `-4.7505`
- `news_risk_high->metal_4h` score `1.3684` n `43` status `ready` deltaP `21.0649` edge `0.0043` maxDD `-0.1223`
- `news_risk_high->crypto_alt_1h` score `1.1698` n `55` status `ready` deltaP `11.3691` edge `0.0721` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `1.0906` n `43` status `ready` deltaP `15.9139` edge `0.0243` maxDD `-0.4938`
- `news_risk_high->fx_1h` score `1.0643` n `55` status `ready` deltaP `16.8018` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6653` n `43` status `ready` deltaP `21.1394` edge `0.0023` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3455` n `139` status `ready` deltaP `11.7577` edge `0.0582` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.2592` n `55` status `ready` deltaP `8.8242` edge `-0.002` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.333` n `139` status `ready` deltaP `4.56` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4314` n `139` status `ready` deltaP `10.2303` edge `0.0286` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4522` n `139` status `ready` deltaP `2.0355` edge `0.0008` maxDD `-0.7879`
- `news_risk_high->crypto_major_1h` score `-0.4851` n `55` status `ready` deltaP `2.5994` edge `0.0083` maxDD `-2.6176`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5725` n `139` status `ready` deltaP `8.8535` edge `-0.0015` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.922` n `139` status `ready` deltaP `-2.8657` edge `0.0086` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9821` n `139` status `ready` deltaP `-0.1163` edge `0.0082` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0442` n `139` status `ready` deltaP `-2.6139` edge `-0.0099` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2657` n `55` status `ready` deltaP `-11.2412` edge `-0.003` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
