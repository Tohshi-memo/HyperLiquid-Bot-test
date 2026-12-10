# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T06:52:27.847053+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10906`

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

- `news_risk_high->crypto_major_24h` score `81.1069` n `49` status `ready` deltaP `45.7873` edge `6.5653` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.9098` n `49` status `ready` deltaP `41.4931` edge `5.5492` maxDD `0.0`
- `news_risk_high->unknown_24h` score `56.9507` n `49` status `ready` deltaP `3.2986` edge `4.7239` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.5926` n `31` status `ready` deltaP `51.372` edge `1.4569` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.2399` n `49` status `ready` deltaP `43.5304` edge `1.247` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.4272` n `49` status `ready` deltaP `30.9638` edge `0.966` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.9167` n `49` status `ready` deltaP `28.0674` edge `0.7189` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.3494` n `31` status `ready` deltaP `29.1208` edge `0.6357` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2654` n `49` status `ready` deltaP `41.3513` edge `0.3787` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8245` n `49` status `ready` deltaP `49.6492` edge `0.1686` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.5655` n `49` status `ready` deltaP `49.1745` edge `0.1402` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8549` n `31` status `ready` deltaP `16.7616` edge `0.3215` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.297` n `49` status `ready` deltaP `45.4704` edge `0.0739` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3883` n `49` status `ready` deltaP `30.3789` edge `0.0146` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3038` n `49` status `ready` deltaP `9.3884` edge `0.2578` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.7072` n `31` status `ready` deltaP `22.084` edge `0.0262` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.7021` n `31` status `ready` deltaP `15.8881` edge `0.0883` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.6133` n `31` status `ready` deltaP `19.7236` edge `0.0212` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5417` n `49` status `ready` deltaP `22.4614` edge `0.0137` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3297` n `49` status `ready` deltaP `17.8663` edge `0.0185` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
