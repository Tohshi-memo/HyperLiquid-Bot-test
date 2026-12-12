# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T03:52:26.451492+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `557.6207` n `31` status `ready` deltaP `2.0833` edge `46.4545` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.5747` n `33` status `ready` deltaP `1.3904` edge `30.7158` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.9692` n `46` status `ready` deltaP `50.6944` edge `5.4928` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.441` n `46` status `ready` deltaP `3.3585` edge `4.6964` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2999` n `46` status `ready` deltaP `36.4583` edge `3.9486` maxDD `0.0`
- `market_context_high->equity_24h` score `28.7759` n `31` status `ready` deltaP `43.2292` edge `2.1098` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2694` n `33` status `ready` deltaP `43.0248` edge `1.0967` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.1485` n `46` status `ready` deltaP `36.7075` edge `1.1182` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5096` n `46` status `ready` deltaP `33.868` edge `0.8556` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.7386` n `46` status `ready` deltaP `59.9789` edge `0.3326` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.6439` n `31` status `ready` deltaP `33.2325` edge `0.5058` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.4116` n `46` status `ready` deltaP `41.1081` edge `0.3925` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7383` n `46` status `ready` deltaP `25.8219` edge `0.469` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4696` n `46` status `ready` deltaP `43.833` edge `0.1684` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.146` n `33` status `ready` deltaP `23.3186` edge `0.3241` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9621` n `46` status `ready` deltaP `51.8226` edge `0.0808` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9039` n `33` status `ready` deltaP `10.0073` edge `0.2055` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7796` n `31` status `ready` deltaP `20.2004` edge `0.1357` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.6121` n `46` status `ready` deltaP `32.8009` edge `0.0171` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5235` n `31` status `ready` deltaP `29.7771` edge `0.0384` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
