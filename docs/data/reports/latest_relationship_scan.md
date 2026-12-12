# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T18:52:31.165552+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10328`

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

- `market_context_high->unknown_24h` score `915.8454` n `33` status `ready` deltaP `2.2569` edge `76.3054` maxDD `0.0`
- `market_context_high->unknown_4h` score `238.6068` n `42` status `ready` deltaP `4.0214` edge `19.8676` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `131.7793` n `37` status `ready` deltaP `4.1673` edge `10.9692` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.0728` n `37` status `ready` deltaP `48.0903` edge `5.5188` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.5654` n `37` status `ready` deltaP `37.1528` edge `3.9661` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9909` n `33` status `ready` deltaP `40.4514` edge `2.0629` maxDD `0.0`
- `news_risk_high->equity_24h` score `13.7942` n `37` status `ready` deltaP `32.3433` edge `0.9511` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5322` n `37` status `ready` deltaP `35.5307` edge `0.8464` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `12.2575` n `33` status `ready` deltaP `34.1225` edge `0.801` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `9.0199` n `42` status `ready` deltaP `22.532` edge `0.6968` maxDD `-4.9618`
- `news_risk_high->commodity_24h` score `8.606` n `37` status `ready` deltaP `46.0633` edge `0.459` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3877` n `37` status `ready` deltaP `57.8876` edge `0.3173` maxDD `-0.0059`
- `news_risk_high->unknown_24h` score `5.1618` n `37` status `ready` deltaP `2.2569` edge `0.4151` maxDD `0.0`
- `news_risk_high->commodity_4h` score `5.0669` n `37` status `ready` deltaP `52.5626` edge `0.0846` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8557` n `37` status `ready` deltaP `38.964` edge `0.1497` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.8144` n `42` status `ready` deltaP `24.5137` edge `0.2885` maxDD `-2.0577`
- `news_risk_high->crypto_alt_4h` score `3.1422` n `37` status `ready` deltaP `21.2962` edge `0.3405` maxDD `-3.0365`
- `market_context_high->fx_24h` score `2.9063` n `33` status `ready` deltaP `35.3062` edge `0.044` maxDD `-0.3081`
- `news_risk_high->crypto_major_1h` score `2.8743` n `37` status `ready` deltaP `12.9188` edge `0.2512` maxDD `-5.8243`
- `news_risk_high->fx_4h` score `2.6272` n `37` status `ready` deltaP `33.5902` edge `0.0131` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
