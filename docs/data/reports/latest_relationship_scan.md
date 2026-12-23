# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T21:52:54.922025+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10128`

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

- `market_context_high->metal_24h` score `-0.2029` n `108` status `ready` deltaP `5.7871` edge `0.0432` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.2522` n `137` status `ready` deltaP `3.4715` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.5363` n `137` status `ready` deltaP `1.9002` edge `0.0002` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7169` n `125` status `ready` deltaP `5.5817` edge `-0.0119` maxDD `-1.7114`
- `market_context_high->fx_4h` score `-0.8236` n `125` status `ready` deltaP `3.5622` edge `0.002` maxDD `-0.8401`
- `market_context_high->index_1h` score `-0.8294` n `137` status `ready` deltaP `-3.8835` edge `-0.0056` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.2569` n `125` status `ready` deltaP `-2.5341` edge `-0.0103` maxDD `-2.3824`
- `market_context_high->commodity_1h` score `-1.9908` n `137` status `ready` deltaP `-6.5792` edge `-0.015` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.1042` n `125` status `ready` deltaP `-9.6976` edge `-0.003` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.2061` n `108` status `ready` deltaP `-14.5834` edge `-0.0335` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.7075` n `108` status `ready` deltaP `-0.1736` edge `-0.088` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.6043` n `125` status `ready` deltaP `2.8744` edge `-0.1739` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.8146` n `137` status `ready` deltaP `-9.217` edge `-0.06` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0088` n `108` status `ready` deltaP `-3.125` edge `-0.0188` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.9255` n `125` status `ready` deltaP `-13.8878` edge `-0.0598` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.2822` n `137` status `ready` deltaP `-8.8804` edge `-0.1142` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.4599` n `137` status `ready` deltaP `-10.6397` edge `-0.1445` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.6186` n `125` status `ready` deltaP `-1.5049` edge `-0.1901` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.7331` n `108` status `ready` deltaP `-15.3935` edge `-0.3576` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-36.9011` n `108` status `ready` deltaP `-25.9259` edge `-1.4938` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
