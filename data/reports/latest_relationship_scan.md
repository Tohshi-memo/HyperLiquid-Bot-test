# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T13:22:25.917660+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11234`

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

- `risk_on_high->unknown_24h` score `788.409` n `54` status `ready` deltaP `3.4722` edge `65.6776` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `788.409` n `54` status `ready` deltaP `3.4722` edge `65.6776` maxDD `0.0`
- `market_context_high->unknown_24h` score `604.377` n `245` status `ready` deltaP `3.4722` edge `50.3416` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.3835` n `54` status `ready` deltaP `4.2683` edge `19.7535` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.3835` n `54` status `ready` deltaP `4.2683` edge `19.7535` maxDD `0.0`
- `market_context_high->unknown_4h` score `150.5626` n `245` status `ready` deltaP `0.1867` edge `12.5629` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.2151` n `54` status `ready` deltaP `-9.5365` edge `4.1085` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.2151` n `54` status `ready` deltaP `-9.5365` edge `4.1085` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.0904` n `245` status `ready` deltaP `-1.6302` edge `3.0454` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `18.5205` n `39` status `ready` deltaP `6.4179` edge `1.5057` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.5682` n `54` status `ready` deltaP `66.3194` edge `0.1185` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5682` n `54` status `ready` deltaP `66.3194` edge `0.1185` maxDD `-0.0622`
- `risk_on_high->fx_4h` score `1.5393` n `54` status `ready` deltaP `22.4368` edge `0.0148` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5393` n `54` status `ready` deltaP `22.4368` edge `0.0148` maxDD `-0.2218`
- `news_risk_high->crypto_major_1h` score `1.4039` n `39` status `ready` deltaP `10.3217` edge `0.1666` maxDD `-2.101`
- `news_risk_high->crypto_alt_1h` score `1.1907` n `39` status `ready` deltaP `4.7444` edge `0.1793` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.6898` n `39` status `ready` deltaP `9.1049` edge `0.0276` maxDD `-0.1318`
- `news_risk_high->commodity_1h` score `0.2062` n `39` status `ready` deltaP `5.6618` edge `0.0443` maxDD `-1.1156`
- `risk_on_high->fx_1h` score `0.044` n `54` status `ready` deltaP `7.4462` edge `0.0034` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.044` n `54` status `ready` deltaP `7.4462` edge `0.0034` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
