# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T08:37:25.423905+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8646`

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

- `market_context_high->equity_24h` score `3.3939` n `43` status `ready` deltaP `14.3814` edge `0.206` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.0201` n `43` status `ready` deltaP `25.4199` edge `0.008` maxDD `-0.0633`
- `market_context_high->fx_1h` score `0.8251` n `74` status `ready` deltaP `13.3638` edge `0.0018` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1473` n `72` status `ready` deltaP `6.6395` edge `0.0076` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.0442` n `74` status `ready` deltaP `5.4054` edge `0.0019` maxDD `-0.2485`
- `market_context_high->commodity_24h` score `0.0039` n `43` status `ready` deltaP `26.9501` edge `-0.0235` maxDD `-10.1198`
- `market_context_high->fx_24h` score `-0.0856` n `43` status `ready` deltaP `5.608` edge `-0.008` maxDD `-0.8958`
- `market_context_high->commodity_1h` score `-0.1512` n `74` status `ready` deltaP `1.2017` edge `0.0072` maxDD `-0.4347`
- `market_context_high->index_24h` score `-0.2298` n `43` status `ready` deltaP `3.5166` edge `0.0101` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-0.5175` n `74` status `ready` deltaP `2.4155` edge `-0.0222` maxDD `-2.1532`
- `market_context_high->metal_4h` score `-0.5324` n `72` status `ready` deltaP `2.9472` edge `0.0082` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.544` n `74` status `ready` deltaP `-2.3993` edge `-0.0044` maxDD `-0.2813`
- `market_context_high->crypto_major_1h` score `-1.6525` n `74` status `ready` deltaP `-5.7048` edge `-0.0315` maxDD `-8.72`
- `market_context_high->commodity_4h` score `-2.1703` n `72` status `ready` deltaP `-18.4112` edge `0.0023` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6615` n `72` status `ready` deltaP `-17.2426` edge `-0.1508` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1648` n `72` status `ready` deltaP `-22.6456` edge `-0.0213` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.7282` n `74` status `ready` deltaP `-9.6213` edge `-0.1206` maxDD `-13.0754`
- `market_context_high->crypto_major_4h` score `-8.8469` n `72` status `ready` deltaP `-8.5705` edge `-0.2296` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.6521` n `72` status `ready` deltaP `-28.9295` edge `-0.602` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-18.7816` n `43` status `ready` deltaP `-34.7626` edge `-0.6633` maxDD `-41.6064`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
