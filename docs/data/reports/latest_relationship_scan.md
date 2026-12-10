# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T13:22:33.165867+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10361`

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

- `market_context_high->unknown_24h` score `845.8151` n `31` status `ready` deltaP `3.2986` edge `70.4626` maxDD `0.0`
- `news_risk_high->unknown_24h` score `168.5255` n `49` status `ready` deltaP `3.2986` edge `14.0218` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.379` n `49` status `ready` deltaP `44.3984` edge `6.5139` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8838` n `49` status `ready` deltaP `39.0625` edge `5.4799` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1822` n `31` status `ready` deltaP `35.8367` edge `2.2833` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.4836` n `31` status `ready` deltaP `46.1806` edge `2.1491` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.9407` n `31` status `ready` deltaP `52.439` edge `1.4788` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.3949` n `31` status `ready` deltaP `15.0369` edge `1.6793` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.245` n `49` status `ready` deltaP `40.0582` edge `1.1039` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.7754` n `49` status `ready` deltaP `32.0308` edge `0.9879` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.9741` n `49` status `ready` deltaP `1.7169` edge `1.0851` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.4827` n `49` status `ready` deltaP `28.6772` edge `0.762` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9154` n `31` status `ready` deltaP `29.7306` edge `0.6788` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.9944` n `49` status `ready` deltaP `40.4833` edge `0.3619` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2894` n `49` status `ready` deltaP `45.1353` edge `0.1541` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0349` n `49` status `ready` deltaP `47.612` edge `0.1064` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.5419` n `31` status `ready` deltaP `15.564` edge `0.3034` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1798` n `49` status `ready` deltaP `44.8606` edge `0.0682` maxDD `-0.183`
- `market_context_high->index_24h` score `3.3054` n `31` status `ready` deltaP `27.4921` edge `0.1309` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3469` n `49` status `ready` deltaP `29.9216` edge `0.0142` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
