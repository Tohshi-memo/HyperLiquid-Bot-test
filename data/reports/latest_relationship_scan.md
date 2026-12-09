# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T03:22:33.378743+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `90.4014` n `53` status `ready` deltaP `55.1953` edge `7.4069` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.7675` n `53` status `ready` deltaP `43.6452` edge `5.7368` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.9724` n `53` status `ready` deltaP `39.1313` edge `1.1707` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7015` n `53` status `ready` deltaP `34.6756` edge `1.1405` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4923` n `53` status `ready` deltaP `31.7419` edge `0.8257` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3854` n `53` status `ready` deltaP `39.4523` edge `0.4028` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4544` n `53` status `ready` deltaP `45.5778` edge `0.1649` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0045` n `53` status `ready` deltaP `45.1618` edge `0.1202` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1849` n `53` status `ready` deltaP `44.2045` edge `0.0783` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9107` n `53` status `ready` deltaP `11.5439` edge `0.294` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7471` n `53` status `ready` deltaP `34.1435` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5313` n `53` status `ready` deltaP `5.9739` edge `0.1841` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5119` n `53` status `ready` deltaP `22.328` edge `0.0121` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4358` n `53` status `ready` deltaP `18.9103` edge `0.0205` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9807` n `53` status `ready` deltaP `4.6595` edge `0.1094` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1385` n `53` status `ready` deltaP `5.0757` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2898` n `53` status `ready` deltaP `0.9745` edge `0.0006` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3611` n `53` status `ready` deltaP `0.0452` edge `0.0273` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6469` n `53` status `ready` deltaP `-5.1661` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6438` n `53` status `ready` deltaP `-10.1809` edge `-0.0037` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
