# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T23:07:27.674118+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->unknown_4h` score `33.2067` n `99` status `ready` deltaP `1.3335` edge `2.765` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.8459` n `81` status `ready` deltaP `30.189` edge `0.0434` maxDD `-0.2671`
- `market_context_high->equity_24h` score `1.9961` n `81` status `ready` deltaP `12.6158` edge `0.1019` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.561` n `81` status `ready` deltaP `10.0116` edge `0.0327` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3947` n `111` status `ready` deltaP `9.1547` edge `0.0002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1087` n `81` status `ready` deltaP `10.1852` edge `0.0141` maxDD `-2.0086`
- `market_context_high->index_1h` score `-0.6466` n `111` status `ready` deltaP `-4.1984` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.8691` n `111` status `ready` deltaP `-1.9475` edge `-0.0033` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.8749` n `99` status `ready` deltaP `0.7329` edge `-0.0068` maxDD `-1.3462`
- `market_context_high->equity_1h` score `-1.0645` n `111` status `ready` deltaP `-2.6878` edge `-0.0255` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-1.2296` n `111` status `ready` deltaP `-5.1074` edge `-0.0057` maxDD `-1.0176`
- `market_context_high->metal_4h` score `-1.2368` n `99` status `ready` deltaP `-4.1267` edge `0.0015` maxDD `-0.8313`
- `market_context_high->equity_4h` score `-1.3044` n `99` status `ready` deltaP `-3.0396` edge `0.0567` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.5606` n `81` status `ready` deltaP `0.8488` edge `-0.101` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.7264` n `99` status `ready` deltaP `-16.7622` edge `0.025` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.8575` n `111` status `ready` deltaP `-7.2032` edge `0.0087` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.912` n `99` status `ready` deltaP `-11.3298` edge `0.0052` maxDD `-0.984`
- `market_context_high->crypto_major_4h` score `-2.0649` n `99` status `ready` deltaP `6.1637` edge `0.1713` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-3.0082` n `111` status `ready` deltaP `-10.2161` edge `-0.0612` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.2559` n `99` status `ready` deltaP `-9.0632` edge `-0.1987` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
