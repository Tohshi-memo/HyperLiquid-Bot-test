# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T10:37:33.316329+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3797`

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

- `news_risk_high->unknown_4h` score `952.4594` n `39` status `ready` deltaP `7.3992` edge `79.3295` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `493.6037` n `36` status `ready` deltaP `6.0659` edge `41.0932` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.1958` n `37` status `ready` deltaP `6.2389` edge `21.2439` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `195.8402` n `39` status `ready` deltaP `-1.6264` edge `16.3406` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.0924` n `39` status `ready` deltaP `9.6346` edge `4.0439` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `4.8987` n `36` status `ready` deltaP `16.0697` edge `0.3671` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7073` n `36` status `ready` deltaP `23.8783` edge `0.1041` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.4814` n `36` status `ready` deltaP `22.1307` edge `0.1011` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2321` n `37` status `ready` deltaP `25.0769` edge `0.0399` maxDD `-0.6858`
- `market_context_high->crypto_major_24h` score `1.9453` n `36` status `ready` deltaP `15.8771` edge `0.1644` maxDD `-6.9842`
- `market_context_high->index_24h` score `1.8774` n `36` status `ready` deltaP `23.368` edge `0.0252` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3269` n `37` status `ready` deltaP `15.7712` edge `0.0272` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.021` n `39` status `ready` deltaP `16.4595` edge `0.0095` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9841` n `37` status `ready` deltaP `7.9351` edge `0.0614` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8826` n `39` status `ready` deltaP `23.0236` edge `-0.0141` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7722` n `39` status `ready` deltaP `14.2003` edge `0.0043` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2413` n `39` status `ready` deltaP `8.2259` edge `0.0018` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.0254` n `36` status `ready` deltaP `12.2328` edge `-0.0159` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.109` n `39` status `ready` deltaP `4.8859` edge `-0.0134` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.2095` n `37` status `ready` deltaP `-10.9139` edge `0.1195` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
