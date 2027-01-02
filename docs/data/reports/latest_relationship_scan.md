# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T02:22:27.168959+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11047`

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

- `news_risk_high->unknown_24h` score `805.9669` n `37` status `ready` deltaP `3.6458` edge `67.1396` maxDD `0.0`
- `risk_on_high->unknown_24h` score `674.8393` n `54` status `ready` deltaP `3.6458` edge `56.2123` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `674.8393` n `54` status `ready` deltaP `3.6458` edge `56.2123` maxDD `0.0`
- `market_context_high->unknown_24h` score `542.1901` n `235` status `ready` deltaP `3.6458` edge `45.1582` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.5632` n `54` status `ready` deltaP `5.6402` edge `19.176` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.5632` n `54` status `ready` deltaP `5.6402` edge `19.176` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.7423` n `245` status `ready` deltaP `1.5586` edge `11.9854` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `122.4312` n `44` status `ready` deltaP `5.6402` edge `10.165` maxDD `0.0`
- `news_risk_high->unknown_1h` score `71.6287` n `44` status `ready` deltaP `-5.2804` edge `6.0258` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.7228` n `54` status `ready` deltaP `-7.8898` edge `4.0565` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7228` n `54` status `ready` deltaP `-7.8898` edge `4.0565` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5981` n `245` status `ready` deltaP `0.0165` edge `2.9934` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `12.1296` n `37` status `ready` deltaP `40.4796` edge `1.3964` maxDD `-7.2279`
- `news_risk_high->equity_24h` score `9.6856` n `37` status `ready` deltaP `48.5877` edge `0.4931` maxDD `-0.1239`
- `news_risk_high->metal_24h` score `7.0489` n `37` status `ready` deltaP `52.9514` edge `0.2344` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_24h` score `5.7645` n `37` status `ready` deltaP `11.5663` edge `0.8451` maxDD `-10.3201`
- `news_risk_high->crypto_major_4h` score `2.2295` n `44` status `ready` deltaP `22.7134` edge `0.2534` maxDD `-7.8524`
- `news_risk_high->metal_4h` score `1.8253` n `44` status `ready` deltaP `26.6492` edge `0.002` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
