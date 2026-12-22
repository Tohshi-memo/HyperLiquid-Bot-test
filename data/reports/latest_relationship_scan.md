# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T21:37:29.236272+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8669`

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

- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4725` n `109` status `ready` deltaP `5.4441` edge `0.0238` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6096` n `115` status `ready` deltaP `-3.1007` edge `-0.0072` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.09` n `115` status `ready` deltaP `5.3022` edge `0.0011` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.1408` n `115` status `ready` deltaP `3.5525` edge `-0.0178` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1722` n `115` status `ready` deltaP `-1.7534` edge `-0.0067` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.3872` n `115` status `ready` deltaP `-8.4106` edge `-0.008` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5746` n `115` status `ready` deltaP `-0.0848` edge `-0.0049` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1244` n `115` status `ready` deltaP `-9.5984` edge `-0.0093` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.4495` n `115` status `ready` deltaP `-6.8211` edge `-0.1019` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1377` n `109` status `ready` deltaP `-4.1571` edge `-0.1339` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.2317` n `115` status `ready` deltaP `-13.9011` edge `-0.1248` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5345` n `109` status `ready` deltaP `2.0992` edge `-0.006` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.7694` n `115` status `ready` deltaP `2.0387` edge `-0.155` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.0283` n `115` status `ready` deltaP `-15.3606` edge `-0.0883` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.4234` n `109` status `ready` deltaP `-20.6709` edge `-0.0787` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.642` n `115` status `ready` deltaP `-9.6082` edge `-0.1184` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-5.8959` n `115` status `ready` deltaP `-1.7166` edge `-0.1712` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.1935` n `109` status `ready` deltaP `-24.6878` edge `-0.9001` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.8879` n `109` status `ready` deltaP `-23.2942` edge `-1.3706` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
