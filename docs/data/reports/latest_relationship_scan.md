# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T05:37:26.736830+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9701`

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

- `market_context_high->unknown_24h` score `740.6795` n `33` status `ready` deltaP `2.0833` edge `61.7094` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.5909` n `33` status `ready` deltaP `2.1526` edge `30.7954` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.0033` n `46` status `ready` deltaP `50.5208` edge `5.4968` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7129` n `46` status `ready` deltaP `3.8076` edge `4.7994` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.161` n `46` status `ready` deltaP `35.9375` edge `3.9405` maxDD `0.0`
- `market_context_high->equity_24h` score `28.2442` n `33` status `ready` deltaP `42.8819` edge `2.0678` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3496` n `33` status `ready` deltaP `42.8723` edge `1.1044` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.8339` n `46` status `ready` deltaP `36.3602` edge `1.0943` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5898` n `46` status `ready` deltaP `33.7155` edge `0.8633` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.5382` n `46` status `ready` deltaP `58.7636` edge `0.324` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.1775` n `33` status `ready` deltaP `32.9072` edge `0.4691` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.6804` n `46` status `ready` deltaP `42.3234` edge `0.4068` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.8045` n `46` status `ready` deltaP `25.9743` edge `0.4735` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3244` n `46` status `ready` deltaP `42.6178` edge `0.1644` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.2122` n `33` status `ready` deltaP `23.471` edge `0.3286` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0655` n `46` status `ready` deltaP `52.8897` edge `0.0823` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9483` n `33` status `ready` deltaP `9.8576` edge `0.2102` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8831` n `33` status `ready` deltaP `20.5493` edge `0.142` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5365` n `46` status `ready` deltaP `31.8863` edge `0.0169` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.318` n `46` status `ready` deltaP `10.1211` edge `0.2541` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
