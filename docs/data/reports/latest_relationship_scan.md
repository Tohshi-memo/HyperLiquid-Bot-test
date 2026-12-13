# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T20:52:26.717336+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10645`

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

- `news_risk_high->unknown_4h` score `769.5182` n `37` status `ready` deltaP `0.8446` edge `64.1281` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `504.7614` n `52` status `ready` deltaP `2.2569` edge `42.0484` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.6052` n `57` status `ready` deltaP `4.4956` edge `16.3643` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `52.9738` n `57` status `ready` deltaP `3.3959` edge `4.3989` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.1092` n `52` status `ready` deltaP `31.25` edge `1.1341` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.976` n `52` status `ready` deltaP `30.6624` edge `0.9863` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.4223` n `52` status `ready` deltaP `16.6399` edge `0.6709` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.1332` n `52` status `ready` deltaP `21.648` edge `0.1638` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7845` n `57` status `ready` deltaP `12.0881` edge `0.2379` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.5809` n `52` status `ready` deltaP `23.4909` edge `0.0972` maxDD `-0.432`
- `news_risk_high->metal_4h` score `1.9691` n `37` status `ready` deltaP `25.3708` edge `0.0291` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.9537` n `57` status `ready` deltaP `6.5977` edge `0.472` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7364` n `57` status `ready` deltaP `16.3618` edge `0.0604` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5744` n `57` status `ready` deltaP `21.5501` edge `0.0187` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5071` n `57` status `ready` deltaP `12.7928` edge `0.0829` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1892` n `52` status `ready` deltaP `25.0268` edge `0.0228` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.0275` n `37` status `ready` deltaP `16.7065` edge `0.0535` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6676` n `57` status `ready` deltaP `3.8949` edge `0.1275` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.5543` n `37` status `ready` deltaP `15.4335` edge `0.0028` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4321` n `57` status `ready` deltaP `14.0745` edge `0.0019` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
