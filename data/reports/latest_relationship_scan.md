# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T07:37:25.443521+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10424`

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

- `market_context_high->unknown_24h` score `393.4547` n `31` status `ready` deltaP `1.2132` edge `32.7798` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `73.0318` n `49` status `ready` deltaP `45.0041` edge `5.8976` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `59.1495` n `49` status `ready` deltaP `37.6083` edge `4.6784` maxDD `0.0`
- `news_risk_high->unknown_1h` score `34.8884` n `49` status `ready` deltaP `1.8666` edge `2.9103` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.6151` n `31` status `ready` deltaP `45.7539` edge `2.1629` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0971` n `31` status `ready` deltaP `53.6585` edge `1.4837` maxDD `0.0`
- `market_context_high->unknown_4h` score `21.9365` n `31` status `ready` deltaP `1.9571` edge `1.8255` maxDD `-0.5073`
- `market_context_high->crypto_alt_24h` score `20.4479` n `31` status `ready` deltaP `34.3825` edge `1.4818` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.3764` n `49` status `ready` deltaP `39.6315` edge `1.1177` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9317` n `49` status `ready` deltaP `33.2503` edge `0.9928` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `11.0477` n `31` status `ready` deltaP `15.6426` edge `1.063` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.5244` n `49` status `ready` deltaP `30.354` edge `0.7543` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9571` n `31` status `ready` deltaP `31.4074` edge `0.6711` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.6987` n `49` status `ready` deltaP `57.4046` edge `0.2631` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.3088` n `49` status `ready` deltaP `44.523` edge `0.1598` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2325` n `49` status `ready` deltaP `33.9547` edge `0.2586` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1168` n `49` status `ready` deltaP `44.4033` edge `0.066` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0122` n `33` status `ready` deltaP `12.7019` edge `0.2799` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3248` n `31` status `ready` deltaP `26.8798` edge `0.1366` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.6766` n `31` status `ready` deltaP `18.7844` edge `0.1502` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
