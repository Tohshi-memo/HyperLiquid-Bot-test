# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T06:22:26.837189+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9366`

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

- `news_risk_high->crypto_major_24h` score `81.3734` n `49` status `ready` deltaP `46.1345` edge `6.5852` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.1128` n `49` status `ready` deltaP `41.8403` edge `5.5638` maxDD `0.0`
- `news_risk_high->unknown_24h` score `55.1423` n `49` status `ready` deltaP `3.2986` edge `4.5732` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.7428` n `31` status `ready` deltaP `51.5244` edge `1.4684` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.4585` n `49` status `ready` deltaP `43.8776` edge `1.2629` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.5774` n `49` status `ready` deltaP `31.1162` edge `0.9775` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.0767` n `49` status `ready` deltaP `28.3723` edge `0.7302` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.5094` n `31` status `ready` deltaP `29.4257` edge `0.647` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2726` n `49` status `ready` deltaP `41.3513` edge `0.3793` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8739` n `49` status `ready` deltaP `49.9964` edge `0.1704` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.6317` n `49` status `ready` deltaP `49.5217` edge `0.1434` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9376` n `31` status `ready` deltaP `17.061` edge `0.3264` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3018` n `49` status `ready` deltaP `45.4704` edge `0.0743` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.4139` n `49` status `ready` deltaP `30.6838` edge `0.0147` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3866` n `49` status `ready` deltaP `9.6878` edge `0.2627` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.7327` n `31` status `ready` deltaP `22.3889` edge `0.0263` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.7309` n `31` status `ready` deltaP `15.8881` edge `0.0907` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.6425` n `31` status `ready` deltaP `20.0285` edge `0.0216` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5369` n `49` status `ready` deltaP `22.4614` edge `0.0133` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3285` n `49` status `ready` deltaP `17.8663` edge `0.0184` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
