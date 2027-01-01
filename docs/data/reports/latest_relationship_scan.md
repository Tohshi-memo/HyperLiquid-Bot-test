# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T03:52:34.337179+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11517`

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

- `risk_on_high->unknown_24h` score `472.6677` n `54` status `ready` deltaP `0.5208` edge `39.3855` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `472.6677` n `54` status `ready` deltaP `0.5208` edge `39.3855` maxDD `0.0`
- `news_risk_high->unknown_24h` score `447.8769` n `79` status `ready` deltaP `0.5208` edge `37.3196` maxDD `0.0`
- `market_context_high->unknown_24h` score `340.0185` n `235` status `ready` deltaP `0.5208` edge `28.3314` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5204` n `54` status `ready` deltaP `5.6402` edge `14.3391` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5204` n `54` status `ready` deltaP `5.6402` edge `14.3391` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1384` n `235` status `ready` deltaP `1.3849` edge `8.6029` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `71.489` n `79` status `ready` deltaP `-8.5766` edge `6.0422` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.573` n `54` status `ready` deltaP `-6.8419` edge `2.4537` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.573` n `54` status `ready` deltaP `-6.8419` edge `2.4537` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.7622` n `235` status `ready` deltaP `1.0383` edge `1.8336` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `21.6204` n `79` status `ready` deltaP `3.1086` edge `1.7974` maxDD `-0.6475`
- `risk_on_high->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3297` n `79` status `ready` deltaP `37.0451` edge `0.0716` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3018` n `54` status `ready` deltaP `19.6928` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3018` n `54` status `ready` deltaP `19.6928` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8388` n `79` status `ready` deltaP `17.7775` edge `-0.0044` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.8157` n `79` status `ready` deltaP `17.6059` edge `0.0108` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.77` n `79` status `ready` deltaP `8.5955` edge `0.1019` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
