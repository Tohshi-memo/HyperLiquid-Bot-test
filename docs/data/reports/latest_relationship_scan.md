# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T07:52:26.421402+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9949`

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

- `market_context_high->unknown_24h` score `776.9315` n `33` status `ready` deltaP `2.0833` edge `64.7304` maxDD `0.0`
- `market_context_high->unknown_4h` score `373.3207` n `33` status `ready` deltaP `3.2197` edge `31.0991` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.5483` n `46` status `ready` deltaP `48.9583` edge `5.4693` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.5716` n `46` status `ready` deltaP `4.5561` edge `4.6993` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.7324` n `46` status `ready` deltaP `34.375` edge `3.9152` maxDD `0.0`
- `market_context_high->equity_24h` score `27.7004` n `33` status `ready` deltaP `41.3194` edge `2.0329` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.0096` n `33` status `ready` deltaP `41.6528` edge `1.0842` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.2901` n `46` status `ready` deltaP `34.7977` edge `1.0594` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.2498` n `46` status `ready` deltaP `32.496` edge `0.8431` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.3112` n `46` status `ready` deltaP `57.2011` edge `0.3155` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `7.989` n `46` status `ready` deltaP `43.8859` edge `0.4221` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.7489` n `33` status `ready` deltaP `31.3447` edge `0.4438` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.6469` n `46` status `ready` deltaP `25.6694` edge `0.4624` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1968` n `46` status `ready` deltaP `54.2616` edge `0.0841` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.1274` n `46` status `ready` deltaP `41.0553` edge `0.1584` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.0546` n `33` status `ready` deltaP `23.1661` edge `0.3175` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9507` n `33` status `ready` deltaP `9.7079` edge `0.2114` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.6861` n `33` status `ready` deltaP `18.9868` edge `0.136` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3205` n `46` status `ready` deltaP `9.9714` edge `0.2553` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
