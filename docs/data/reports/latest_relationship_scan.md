# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T07:07:32.485832+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10228`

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

- `news_risk_high->crypto_major_24h` score `80.9742` n `49` status `ready` deltaP `45.6137` edge `6.5554` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.8132` n `49` status `ready` deltaP `41.3194` edge `5.5423` maxDD `0.0`
- `news_risk_high->unknown_24h` score `62.5211` n `49` status `ready` deltaP `3.2986` edge `5.1881` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.5084` n `31` status `ready` deltaP `51.2195` edge `1.4509` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.1253` n `49` status `ready` deltaP `43.3568` edge `1.2386` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.343` n `49` status `ready` deltaP `30.8113` edge `0.96` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.8397` n `49` status `ready` deltaP `27.915` edge `0.7135` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.2724` n `31` status `ready` deltaP `28.9684` edge `0.6303` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.263` n `49` status `ready` deltaP `41.3513` edge `0.3785` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7999` n `49` status `ready` deltaP `49.4756` edge `0.1677` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.5276` n `49` status `ready` deltaP `49.0009` edge `0.1382` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8201` n `31` status `ready` deltaP `16.6119` edge `0.3196` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2946` n `49` status `ready` deltaP `45.4704` edge `0.0737` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3749` n `49` status `ready` deltaP `30.2265` edge `0.0145` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2691` n `49` status `ready` deltaP `9.2387` edge `0.2559` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6938` n `31` status `ready` deltaP `21.9316` edge `0.0261` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.6707` n `31` status `ready` deltaP `15.7356` edge `0.0867` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.5975` n `31` status `ready` deltaP `19.5712` edge `0.0209` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5417` n `49` status `ready` deltaP `22.4614` edge `0.0137` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3297` n `49` status `ready` deltaP `17.8663` edge `0.0185` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
