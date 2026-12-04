# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T16:37:26.641420+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6783`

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

- `market_context_high->unknown_4h` score `285.5459` n `116` status `ready` deltaP `1.6296` edge `23.7913` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6955` n `116` status `ready` deltaP `37.7455` edge `0.232` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.3356` n `116` status `ready` deltaP `15.7747` edge `1.468` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.9992` n `116` status `ready` deltaP `11.3566` edge `0.2772` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.6206` n `116` status `ready` deltaP `16.4529` edge `0.5752` maxDD `-24.836`
- `market_context_high->index_24h` score `0.9439` n `116` status `ready` deltaP `12.3983` edge `0.0487` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4285` n `116` status `ready` deltaP `12.1774` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0195` n `116` status `ready` deltaP `20.2647` edge `0.0471` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0739` n `116` status `ready` deltaP `8.9886` edge `0.0016` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3282` n `116` status `ready` deltaP `2.0958` edge `0.0001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6283` n `116` status `ready` deltaP `-4.1916` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6925` n `116` status `ready` deltaP `1.6415` edge `0.0991` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8824` n `116` status `ready` deltaP `-2.6178` edge `0.0389` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9873` n `116` status `ready` deltaP `-7.4179` edge `-0.0144` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0313` n `116` status `ready` deltaP `-3.1385` edge `-0.0185` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.2256` n `116` status `ready` deltaP `-2.3496` edge `0.0617` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9423` n `116` status `ready` deltaP `-12.6472` edge `0.0101` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0847` n `116` status `ready` deltaP `-4.393` edge `0.0175` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.759` n `116` status `ready` deltaP `-15.6329` edge `-0.0325` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6367` n `116` status `ready` deltaP `2.8736` edge `-0.139` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
