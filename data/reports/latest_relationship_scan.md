# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T22:22:33.180640+00:00`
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

- `market_context_high->metal_24h` score `-0.1912` n `108` status `ready` deltaP `5.7871` edge `0.0447` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.2999` n `139` status `ready` deltaP `2.8755` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4993` n `139` status `ready` deltaP `2.5514` edge `0.0006` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7489` n `127` status `ready` deltaP `5.6774` edge `-0.0131` maxDD `-1.9944`
- `market_context_high->index_1h` score `-0.7857` n `139` status `ready` deltaP `-3.1168` edge `-0.0051` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.1938` n `127` status `ready` deltaP `-1.7404` edge `-0.0075` maxDD `-2.3824`
- `market_context_high->fx_4h` score `-1.3348` n `127` status `ready` deltaP `2.7307` edge `0.0019` maxDD `-0.8401`
- `market_context_high->commodity_1h` score `-1.9791` n `139` status `ready` deltaP `-6.2982` edge `-0.0159` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.043` n `127` status `ready` deltaP `-9.1583` edge `-0.0015` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.1983` n `108` status `ready` deltaP `-14.5834` edge `-0.0325` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.6305` n `108` status `ready` deltaP `0.1737` edge `-0.0839` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.476` n `127` status `ready` deltaP `3.5421` edge `-0.1619` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.7183` n `139` status `ready` deltaP `-8.4188` edge `-0.0573` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0112` n `108` status `ready` deltaP `-3.125` edge `-0.019` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.6887` n `127` status `ready` deltaP `-12.9681` edge `-0.0462` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.153` n `139` status `ready` deltaP `-8.0612` edge `-0.1089` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.3038` n `139` status `ready` deltaP `-9.7995` edge `-0.1371` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.4209` n `127` status `ready` deltaP `-0.6986` edge `-0.179` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.6543` n `108` status `ready` deltaP `-15.3935` edge `-0.3475` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-36.5241` n `108` status `ready` deltaP `-25.5787` edge `-1.4647` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
