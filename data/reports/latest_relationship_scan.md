# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T17:07:26.865024+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10384`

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

- `market_context_high->unknown_24h` score `902.8614` n `33` status `ready` deltaP `2.2569` edge `75.2234` maxDD `0.0`
- `market_context_high->unknown_4h` score `364.4487` n `35` status `ready` deltaP `3.5453` edge `30.3576` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `92.7602` n `44` status `ready` deltaP `5.0081` edge `7.712` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.4412` n `44` status `ready` deltaP `48.0903` edge `5.5495` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.378` n `44` status `ready` deltaP `36.2847` edge `4.0396` maxDD `0.0`
- `market_context_high->equity_24h` score `27.7761` n `33` status `ready` deltaP `40.4514` edge `2.045` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.7806` n `44` status `ready` deltaP `33.6332` edge `1.0247` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.1106` n `35` status `ready` deltaP `37.1603` edge `0.9559` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `11.3636` n `33` status `ready` deltaP `33.2544` edge `0.7323` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `10.6307` n `44` status `ready` deltaP `29.8226` edge `0.726` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.8623` n `44` status `ready` deltaP `49.1477` edge `0.4598` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3849` n `44` status `ready` deltaP `58.3176` edge `0.3142` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.3902` n `44` status `ready` deltaP `25.291` edge `0.3602` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1413` n `44` status `ready` deltaP `53.8525` edge `0.0822` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `5.0474` n `35` status `ready` deltaP `25.1612` edge `0.3036` maxDD `-2.0577`
- `news_risk_high->index_24h` score `4.7773` n `44` status `ready` deltaP `38.1787` edge `0.1484` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.8007` n `33` status `ready` deltaP `34.0909` edge `0.0433` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.652` n `44` status `ready` deltaP `33.3148` edge `0.017` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.3703` n `33` status `ready` deltaP `16.209` edge `0.1282` maxDD `-0.432`
- `market_context_high->metal_4h` score `1.9488` n `35` status `ready` deltaP `15.8275` edge `0.0775` maxDD `-0.3158`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
