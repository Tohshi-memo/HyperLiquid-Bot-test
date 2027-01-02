# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T09:52:32.265571+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11118`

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

- `risk_on_high->unknown_24h` score `755.1186` n `54` status `ready` deltaP `3.4722` edge `62.9034` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `755.1186` n `54` status `ready` deltaP `3.4722` edge `62.9034` maxDD `0.0`
- `market_context_high->unknown_24h` score `612.1782` n `237` status `ready` deltaP `3.4722` edge `50.9917` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.4263` n `54` status `ready` deltaP `4.2683` edge `19.8404` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.4263` n `54` status `ready` deltaP `4.2683` edge `19.8404` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.6054` n `245` status `ready` deltaP `0.1867` edge `12.6498` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `83.3107` n `30` status `ready` deltaP `4.2683` edge `6.9141` maxDD `0.0`
- `risk_on_high->unknown_1h` score `51.7214` n `54` status `ready` deltaP `-9.2371` edge `4.3987` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `51.7214` n `54` status `ready` deltaP `-9.2371` edge `4.3987` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `39.5967` n `245` status `ready` deltaP `-1.3308` edge `3.3356` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `28.4005` n `38` status `ready` deltaP `1.3867` edge `2.379` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `10.3084` n `30` status `ready` deltaP `37.2765` edge `0.6174` maxDD `-0.2168`
- `news_risk_high->crypto_major_4h` score `7.9593` n `30` status `ready` deltaP `26.6667` edge `0.5115` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `news_risk_high->equity_4h` score `1.9023` n `30` status `ready` deltaP `14.3801` edge `0.1219` maxDD `-1.7396`
- `news_risk_high->metal_4h` score `1.75` n `30` status `ready` deltaP `35.7521` edge `0.0094` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `news_risk_high->crypto_major_1h` score `1.3653` n `38` status `ready` deltaP `6.6105` edge `0.1864` maxDD `-2.101`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
