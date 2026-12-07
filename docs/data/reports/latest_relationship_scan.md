# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T01:52:25.255368+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5891`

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

- `news_risk_high->crypto_major_24h` score `91.0316` n `43` status `ready` deltaP `50.9084` edge `7.488` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.5533` n `43` status `ready` deltaP `55.5233` edge `5.9731` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.678` n `43` status `ready` deltaP `37.0155` edge `1.2436` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3763` n `53` status `ready` deltaP `35.5902` edge `1.1073` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4693` n `53` status `ready` deltaP `32.5041` edge `0.8187` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.4756` n `43` status `ready` deltaP `38.788` edge `0.1286` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3567` n `53` status `ready` deltaP `39.3264` edge `0.0418` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2629` n `53` status `ready` deltaP `39.6313` edge `0.026` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.9682` n `43` status `ready` deltaP `32.7438` edge `0.0333` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.7835` n `53` status `ready` deltaP `11.5439` edge `0.2834` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.7333` n `43` status `ready` deltaP `18.4512` edge `0.0718` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.4114` n `53` status `ready` deltaP `5.2254` edge `0.1791` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2983` n `53` status `ready` deltaP `20.4987` edge `0.0065` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8236` n `53` status `ready` deltaP `12.7726` edge `0.0104` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3385` n `53` status `ready` deltaP `7.3212` edge `0.0063` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `-0.0147` n `53` status `ready` deltaP `-1.4381` edge `0.0671` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.2012` n `53` status `ready` deltaP `2.0224` edge `0.001` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.662` n `53` status `ready` deltaP `-2.0506` edge `0.0162` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-0.7081` n `43` status `ready` deltaP `-3.1412` edge `0.0194` maxDD `-0.8063`
- `news_risk_high->index_1h` score `-0.7902` n `53` status `ready` deltaP `-7.5613` edge `-0.0046` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
