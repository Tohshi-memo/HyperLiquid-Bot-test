# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T10:22:47.775111+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `42.9529` n `35` status `ready` deltaP `-0.988` edge `3.6136` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `0.8997` n `35` status `ready` deltaP `12.8571` edge `0.0021` maxDD `-0.0268`
- `news_risk_high->metal_1h` score `0.7303` n `35` status `ready` deltaP `12.4209` edge `-0.0006` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.2931` n `35` status `ready` deltaP `8.3533` edge `0.0323` maxDD `-1.3663`
- `market_context_high->metal_24h` score `0.1765` n `140` status `ready` deltaP `10.9953` edge `0.0492` maxDD `-3.6233`
- `news_risk_high->crypto_major_1h` score `0.0338` n `35` status `ready` deltaP `8.6655` edge `0.0094` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3832` n `140` status `ready` deltaP `3.8495` edge `0.0039` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4195` n `140` status `ready` deltaP `2.8443` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6293` n `140` status `ready` deltaP `8.0314` edge `-0.0033` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6353` n `140` status `ready` deltaP `0.0` edge `-0.0018` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0018` n `140` status `ready` deltaP `-1.7537` edge `-0.0102` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0446` n `140` status `ready` deltaP `-4.4295` edge `0.0033` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.0742` n `140` status `ready` deltaP `0.3441` edge `0.0121` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-1.0758` n `140` status `ready` deltaP `-1.1542` edge `0.0031` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6451` n `140` status `ready` deltaP `-0.1045` edge `-0.0021` maxDD `-1.0771`
- `news_risk_high->commodity_1h` score `-1.7948` n `35` status `ready` deltaP `-13.1822` edge `-0.0076` maxDD `-0.3265`
- `news_risk_high->index_1h` score `-2.3511` n `35` status `ready` deltaP `-24.2986` edge `-0.0064` maxDD `-0.2026`
- `market_context_high->equity_4h` score `-2.4912` n `140` status `ready` deltaP `-7.8484` edge `-0.0098` maxDD `-12.5811`
- `news_risk_high->equity_1h` score `-2.6364` n `35` status `ready` deltaP `-17.5107` edge `-0.0456` maxDD `-1.2556`
- `market_context_high->equity_1h` score `-2.7844` n `140` status `ready` deltaP `-3.9393` edge `-0.0244` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
