# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T14:52:33.931091+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10657`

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

- `market_context_high->unknown_24h` score `863.1887` n `31` status `ready` deltaP `3.2986` edge `71.9104` maxDD `0.0`
- `news_risk_high->unknown_24h` score `185.8991` n `49` status `ready` deltaP `3.2986` edge `15.4696` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6738` n `49` status `ready` deltaP `44.9193` edge `6.535` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.7233` n `49` status `ready` deltaP `38.5417` edge `5.47` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.0218` n `31` status `ready` deltaP `35.3159` edge `2.2734` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.2836` n `31` status `ready` deltaP `45.6597` edge `2.1359` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0099` n `31` status `ready` deltaP `52.1341` edge `1.4866` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6897` n `31` status `ready` deltaP `15.5578` edge `1.7004` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.0449` n `49` status `ready` deltaP `39.5373` edge `1.0907` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8446` n `49` status `ready` deltaP `31.7259` edge `0.9957` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4233` n `49` status `ready` deltaP `28.2198` edge `0.7601` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.856` n `31` status `ready` deltaP `29.2732` edge `0.6769` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.8349` n `49` status `ready` deltaP `39.6152` edge `0.3544` maxDD `-0.5806`
- `market_context_high->unknown_4h` score `5.7931` n `31` status `ready` deltaP `2.1096` edge `0.4792` maxDD `-0.5073`
- `news_risk_high->index_24h` score `5.2159` n `49` status `ready` deltaP `44.4409` edge `0.1526` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0085` n `49` status `ready` deltaP `47.612` edge `0.1042` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7674` n `31` status `ready` deltaP `16.0131` edge `0.3192` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.151` n `49` status `ready` deltaP `44.8606` edge `0.0658` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2318` n `31` status `ready` deltaP `26.7977` edge `0.1294` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4029` n `49` status `ready` deltaP `30.5314` edge `0.0148` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
