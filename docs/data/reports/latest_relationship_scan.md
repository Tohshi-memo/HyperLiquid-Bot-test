# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T18:37:29.892105+00:00`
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

- `market_context_high->unknown_24h` score `915.3018` n `33` status `ready` deltaP `2.2569` edge `76.2601` maxDD `0.0`
- `market_context_high->unknown_4h` score `225.2654` n `41` status `ready` deltaP `3.9634` edge `18.7562` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `130.06` n `38` status `ready` deltaP `4.231` edge `10.8255` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.852` n `38` status `ready` deltaP `48.0903` edge `5.5004` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.5971` n `38` status `ready` deltaP `36.9792` edge `3.9699` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9645` n `33` status `ready` deltaP `40.4514` edge `2.0607` maxDD `0.0`
- `news_risk_high->equity_24h` score `13.8629` n `38` status `ready` deltaP `32.5567` edge `0.9554` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `12.132` n `33` status `ready` deltaP `33.9489` edge `0.7917` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `11.9304` n `38` status `ready` deltaP `33.1836` edge `0.8119` maxDD `-2.1139`
- `market_context_high->crypto_major_4h` score `9.8662` n `41` status `ready` deltaP `24.3903` edge `0.7391` maxDD `-4.028`
- `news_risk_high->commodity_24h` score `8.6454` n `38` status `ready` deltaP `46.6009` edge `0.4587` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3898` n `38` status `ready` deltaP `57.9587` edge `0.317` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `5.1045` n `41` status `ready` deltaP `26.2195` edge `0.3013` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0792` n `38` status `ready` deltaP `52.776` edge `0.0842` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8367` n `38` status `ready` deltaP `38.8615` edge `0.1488` maxDD `-0.0523`
- `news_risk_high->crypto_alt_4h` score `3.2431` n `38` status `ready` deltaP `21.8549` edge `0.3497` maxDD `-3.0365`
- `market_context_high->fx_24h` score `2.8912` n `33` status `ready` deltaP `35.1326` edge `0.0439` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.6581` n `38` status `ready` deltaP `33.9458` edge `0.0133` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4729` n `33` status `ready` deltaP `17.2507` edge `0.1298` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `2.4365` n `33` status `ready` deltaP `14.757` edge `0.3513` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
