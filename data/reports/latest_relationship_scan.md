# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T18:37:38.078525+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10909`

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

- `market_context_high->unknown_24h` score `907.4766` n `31` status `ready` deltaP `3.2929` edge `75.6011` maxDD `0.0`
- `news_risk_high->unknown_24h` score `230.187` n `49` status `ready` deltaP `3.2929` edge `19.1603` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.479` n `49` status `ready` deltaP `45.0041` edge `6.5182` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.8331` n `49` status `ready` deltaP `38.6482` edge `5.3951` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.1315` n `31` status `ready` deltaP `35.4224` edge `2.1985` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.9323` n `31` status `ready` deltaP `45.7539` edge `2.106` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.043` n `31` status `ready` deltaP `52.968` edge `1.4838` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.4949` n `31` status `ready` deltaP `15.6426` edge `1.6836` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.6936` n `49` status `ready` deltaP `39.6315` edge `1.0608` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8777` n `49` status `ready` deltaP `32.5598` edge `0.9929` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.9416` n `49` status `ready` deltaP `1.8666` edge `1.0814` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.3343` n `49` status `ready` deltaP `28.9069` edge `0.7481` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.767` n `31` status `ready` deltaP `29.9603` edge `0.6649` maxDD `-2.0577`
- `market_context_high->unknown_4h` score `9.7531` n `31` status `ready` deltaP `2.7103` edge `0.8052` maxDD `-0.5073`
- `news_risk_high->commodity_24h` score `6.363` n `49` status `ready` deltaP `37.4209` edge `0.3297` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.2648` n `49` status `ready` deltaP `48.5658` edge `0.1192` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1936` n `49` status `ready` deltaP `44.523` edge `0.1502` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.7578` n `31` status `ready` deltaP `15.8634` edge `0.3194` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0143` n `49` status `ready` deltaP `43.8574` edge `0.0611` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2096` n `31` status `ready` deltaP `26.8798` edge `0.127` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
