# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T03:37:42.561545+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10928`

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

- `market_context_high->unknown_24h` score `567.405` n `31` status `ready` deltaP `3.2929` edge `47.2618` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `75.6874` n `49` status `ready` deltaP `45.0041` edge `6.1189` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `61.8915` n `49` status `ready` deltaP `37.6083` edge `4.9069` maxDD `0.0`
- `market_context_high->equity_24h` score `28.7355` n `31` status `ready` deltaP `45.7539` edge `2.0896` maxDD `0.0`
- `news_risk_high->unknown_1h` score `25.7456` n `49` status `ready` deltaP `2.166` edge `2.1464` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `23.1899` n `31` status `ready` deltaP `34.3825` edge `1.7103` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.4665` n `31` status `ready` deltaP `54.4207` edge `1.5094` maxDD `0.0`
- `market_context_high->unknown_4h` score `16.0912` n `31` status `ready` deltaP `2.8718` edge `1.3323` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.4968` n `49` status `ready` deltaP `39.6315` edge `1.0444` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3011` n `49` status `ready` deltaP `34.0125` edge `1.0185` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `13.7033` n `31` status `ready` deltaP `15.6426` edge `1.2843` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.7638` n `49` status `ready` deltaP `30.8113` edge `0.7712` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.1965` n `31` status `ready` deltaP `31.8647` edge `0.688` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.7592` n `49` status `ready` deltaP `54.6316` edge `0.2033` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3933` n `49` status `ready` deltaP `33.9547` edge `0.272` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1708` n `49` status `ready` deltaP `44.523` edge `0.1483` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0504` n `31` status `ready` deltaP `17.2107` edge `0.3348` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0976` n `49` status `ready` deltaP `44.4033` edge `0.0644` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1868` n `31` status `ready` deltaP `26.8798` edge `0.1251` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.8814` n `31` status `ready` deltaP `19.3941` edge `0.1632` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
