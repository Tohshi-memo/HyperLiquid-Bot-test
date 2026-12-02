# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T03:37:27.987521+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7828`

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

- `market_context_high->unknown_4h` score `171.336` n `116` status `ready` deltaP `0.7149` edge `14.2799` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0158` n `116` status `ready` deltaP `29.7594` edge `0.2286` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3468` n `116` status `ready` deltaP `10.6804` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1663` n `116` status `ready` deltaP `7.6167` edge `-0.0011` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.334` n `116` status `ready` deltaP `16.2716` edge `0.0284` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6454` n `116` status `ready` deltaP `-4.0419` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6747` n `116` status `ready` deltaP `-3.2934` edge `-0.0084` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.844` n `116` status `ready` deltaP `-5.0227` edge `-0.012` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.8641` n `116` status `ready` deltaP `10.3553` edge `0.2973` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2171` n `116` status `ready` deltaP `-2.5759` edge `-0.0458` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2508` n `116` status `ready` deltaP `-2.7059` edge `-0.0335` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.6029` n `116` status `ready` deltaP `-4.6459` edge `0.0243` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6734` n `116` status `ready` deltaP `-12.9836` edge `0.0066` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0893` n `116` status `ready` deltaP `-13.1045` edge `-0.0057` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3694` n `116` status `ready` deltaP `-10.2975` edge `-0.0356` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.4094` n `116` status `ready` deltaP `-3.874` edge `-0.0794` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7676` n `116` status `ready` deltaP `-8.5846` edge `-0.0421` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.7521` n `116` status `ready` deltaP `-6.1542` edge `-0.2551` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.0709` n `116` status `ready` deltaP `0.5927` edge `-0.4902` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.5848` n `116` status `ready` deltaP `-3.2432` edge `-0.026` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
