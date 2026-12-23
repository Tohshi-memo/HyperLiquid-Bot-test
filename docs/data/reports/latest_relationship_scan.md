# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T18:37:48.799642+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10160`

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

- `market_context_high->metal_24h` score `-0.3105` n `108` status `ready` deltaP `5.7871` edge `0.0294` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4328` n `124` status `ready` deltaP `1.2893` edge `-0.0019` maxDD `-0.421`
- `market_context_high->commodity_4h` score `-0.779` n `118` status `ready` deltaP `4.4569` edge `-0.0136` maxDD `-1.6121`
- `market_context_high->metal_1h` score `-0.7957` n `124` status `ready` deltaP `-2.1875` edge `-0.0058` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-0.8343` n `118` status `ready` deltaP `3.3898` edge `0.0016` maxDD `-0.8265`
- `market_context_high->index_4h` score `-1.5497` n `118` status `ready` deltaP `-12.2675` edge `-0.0092` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.7362` n `124` status `ready` deltaP `-9.0207` edge `-0.0097` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-1.9046` n `124` status `ready` deltaP `-7.5816` edge `-0.0173` maxDD `-1.9366`
- `market_context_high->index_24h` score `-2.2724` n `108` status `ready` deltaP `-14.5834` edge `-0.042` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3241` n `118` status `ready` deltaP `-5.5239` edge `-0.0229` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.1844` n `108` status `ready` deltaP `-2.4305` edge `-0.1127` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.895` n `118` status `ready` deltaP `-17.3522` edge `-0.1256` maxDD `-12.646`
- `market_context_high->fx_24h` score `-3.9944` n `108` status `ready` deltaP `-3.125` edge `-0.0176` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0354` n `118` status `ready` deltaP `0.3591` edge `-0.2124` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.7191` n `124` status `ready` deltaP `-14.8831` edge `-0.0976` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.6245` n `124` status `ready` deltaP `-10.31` edge `-0.1332` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.8193` n `124` status `ready` deltaP `-12.2223` edge `-0.1639` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.3728` n `118` status `ready` deltaP `-4.5422` edge `-0.2327` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.421` n `108` status `ready` deltaP `-15.3935` edge `-0.4458` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.3866` n `108` status `ready` deltaP `-26.794` edge `-1.6118` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
