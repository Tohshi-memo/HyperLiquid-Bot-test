# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T21:07:31.199474+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5961`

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

- `news_risk_high->crypto_major_24h` score `91.4835` n `53` status `ready` deltaP `58.1467` edge `7.4774` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.3723` n `53` status `ready` deltaP `46.0757` edge `5.771` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.9731` n `53` status `ready` deltaP `40.5202` edge `1.1615` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4996` n `53` status `ready` deltaP `33.4561` edge `1.1318` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2721` n `53` status `ready` deltaP `30.3699` edge `0.8165` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5141` n `53` status `ready` deltaP `40.1467` edge `0.4089` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.7288` n `53` status `ready` deltaP `48.182` edge `0.1704` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.0164` n `53` status `ready` deltaP `40.8215` edge `0.0668` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.886` n `53` status `ready` deltaP `41.3081` edge `0.0727` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9311` n `53` status `ready` deltaP `36.2777` edge `0.0207` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8807` n `53` status `ready` deltaP `11.3942` edge `0.2925` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5169` n `53` status `ready` deltaP `5.8242` edge `0.1839` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3735` n `53` status `ready` deltaP `21.1085` edge `0.0087` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3256` n `53` status `ready` deltaP `17.7127` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.2387` n `53` status `ready` deltaP `5.5741` edge `0.1248` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1157` n `53` status `ready` deltaP `4.7763` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1856` n `53` status `ready` deltaP `2.1721` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3683` n `53` status `ready` deltaP `-0.4039` edge `0.0297` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6392` n `53` status `ready` deltaP `-5.0164` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3378` n `53` status `ready` deltaP `-5.8406` edge `0.0066` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
