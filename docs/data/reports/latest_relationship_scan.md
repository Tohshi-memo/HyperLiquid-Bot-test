# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T11:07:29.036855+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10381`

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

- `market_context_high->unknown_24h` score `831.3371` n `31` status `ready` deltaP `3.2986` edge `69.2561` maxDD `0.0`
- `news_risk_high->unknown_24h` score `154.0475` n `49` status `ready` deltaP `3.2986` edge `12.8153` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.038` n `49` status `ready` deltaP `44.0512` edge `6.4878` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.9193` n `49` status `ready` deltaP `39.2361` edge `5.4817` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2177` n `31` status `ready` deltaP `36.0103` edge `2.2851` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.9033` n `31` status `ready` deltaP `46.7014` edge `2.1806` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.1477` n `31` status `ready` deltaP `51.6768` edge `1.4178` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.0539` n `31` status `ready` deltaP `14.6897` edge `1.6532` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.6646` n `49` status `ready` deltaP `40.579` edge `1.1354` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `14.8101` n `49` status `ready` deltaP `1.5672` edge `1.2391` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `12.9824` n `49` status `ready` deltaP `31.2686` edge `0.9269` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.7135` n `49` status `ready` deltaP `27.7625` edge `0.704` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.1462` n `31` status `ready` deltaP `28.8159` edge `0.6208` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1886` n `49` status `ready` deltaP `41.3513` edge `0.3723` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4528` n `49` status `ready` deltaP `46.6978` edge `0.1573` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.2977` n `49` status `ready` deltaP `48.8273` edge `0.1202` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.6462` n `31` status `ready` deltaP `16.1628` edge `0.3081` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.273` n `49` status `ready` deltaP `45.4704` edge `0.0719` maxDD `-0.183`
- `market_context_high->index_24h` score `3.4688` n `31` status `ready` deltaP `29.0546` edge `0.1341` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3749` n `49` status `ready` deltaP `30.2265` edge `0.0145` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
