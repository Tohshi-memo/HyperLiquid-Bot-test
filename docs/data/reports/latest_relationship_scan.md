# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T15:07:34.085336+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10132`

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

- `market_context_high->unknown_24h` score `888.9167` n `33` status `ready` deltaP `2.0833` edge `74.0625` maxDD `0.0`
- `market_context_high->unknown_4h` score `420.8481` n `33` status `ready` deltaP `3.3721` edge `35.0587` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `79.2071` n `46` status `ready` deltaP `5.3046` edge `6.5806` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.9176` n `46` status `ready` deltaP `48.0903` edge `5.5892` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.9696` n `46` status `ready` deltaP `36.2847` edge `4.0889` maxDD `0.0`
- `market_context_high->equity_24h` score `27.4502` n `33` status `ready` deltaP `40.2778` edge `2.019` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.04` n `46` status `ready` deltaP `33.7561` edge `1.0455` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.8141` n `33` status `ready` deltaP `39.5187` edge `0.9988` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.0543` n `46` status `ready` deltaP `30.3619` edge `0.7577` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `9.986` n `33` status `ready` deltaP `33.2544` edge `0.6175` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.7931` n `46` status `ready` deltaP `48.747` edge `0.4567` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.4` n `46` status `ready` deltaP `58.4164` edge `0.3148` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `6.1317` n `46` status `ready` deltaP `26.2792` edge `0.4154` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0241` n `46` status `ready` deltaP `52.4323` edge `0.0819` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.732` n `46` status `ready` deltaP `37.583` edge `0.1486` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.5394` n `33` status `ready` deltaP `23.7759` edge `0.2705` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9486` n `39` status `ready` deltaP `13.9721` edge `0.1828` maxDD `-1.0848`
- `market_context_high->fx_24h` score `2.6763` n `33` status `ready` deltaP `32.702` edge `0.0422` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5609` n `46` status `ready` deltaP `32.1911` edge `0.0169` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.2908` n `33` status `ready` deltaP `15.5145` edge `0.1262` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
