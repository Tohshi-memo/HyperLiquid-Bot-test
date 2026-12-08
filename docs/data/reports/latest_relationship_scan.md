# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T15:37:27.771975+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8889` n `53` status `ready` deltaP `59.9294` edge `7.4993` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.4598` n `53` status `ready` deltaP `49.7989` edge `5.8368` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.2492` n `53` status `ready` deltaP `43.9063` edge `1.3286` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8491` n `53` status `ready` deltaP `34.6756` edge `1.1528` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5293` n `53` status `ready` deltaP `31.5894` edge `0.8298` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3784` n `53` status `ready` deltaP `39.155` edge `0.4042` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9251` n `53` status `ready` deltaP `49.9918` edge `0.1747` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.937` n `53` status `ready` deltaP `41.7655` edge `0.0739` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.3811` n `53` status `ready` deltaP `37.4546` edge `0.0363` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0666` n `53` status `ready` deltaP `12.1427` edge `0.303` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0406` n `53` status `ready` deltaP `37.4972` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5649` n `53` status `ready` deltaP `5.6745` edge `0.1889` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3479` n `53` status `ready` deltaP `20.8036` edge `0.0086` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3352` n `53` status `ready` deltaP `17.7127` edge `0.0201` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.3003` n `53` status `ready` deltaP `5.879` edge `0.1279` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.105` n `53` status `ready` deltaP `4.6266` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2132` n `53` status `ready` deltaP `1.8727` edge `0.001` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3143` n `53` status `ready` deltaP `-0.1045` edge `0.0322` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6399` n `53` status `ready` deltaP `-5.0164` edge `-0.0023` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1225` n `53` status `ready` deltaP `-2.6455` edge `0.0129` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
