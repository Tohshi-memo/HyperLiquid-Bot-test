# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T07:37:26.576027+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.8664` n `53` status `ready` deltaP `60.6227` edge `7.4928` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.186` n `53` status `ready` deltaP `54.6516` edge `5.9483` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.7967` n `53` status `ready` deltaP `46.6793` edge `1.5224` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0313` n `53` status `ready` deltaP `35.4378` edge `1.1629` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6461` n `53` status `ready` deltaP `31.8943` edge `0.8375` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0878` n `53` status `ready` deltaP `51.7249` edge `0.1767` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.9543` n `53` status `ready` deltaP `33.6091` edge `0.3225` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.6924` n `53` status `ready` deltaP `41.0033` edge `0.0586` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1238` n `53` status `ready` deltaP `36.0681` edge `0.0241` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0782` n `53` status `ready` deltaP `37.802` edge `0.0228` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9358` n `53` status `ready` deltaP `11.6936` edge `0.2951` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.421` n `53` status `ready` deltaP `4.926` edge `0.1819` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2624` n `53` status `ready` deltaP `19.5841` edge `0.0096` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.213` n `53` status `ready` deltaP `16.8145` edge `0.0159` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.2906` n `53` status `ready` deltaP `2.6778` edge `0.0651` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1673` n `53` status `ready` deltaP `5.3751` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2539` n `53` status `ready` deltaP `1.4236` edge `0.0006` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.7279` n `53` status `ready` deltaP `-6.5134` edge `-0.0036` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.7747` n `53` status `ready` deltaP `-2.35` edge `0.0088` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.0357` n `53` status `ready` deltaP `-1.6056` edge `0.0171` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
