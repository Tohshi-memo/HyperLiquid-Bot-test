# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T21:22:28.628806+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10129`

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

- `market_context_high->fx_1h` score `-0.2124` n `135` status `ready` deltaP `3.9399` edge `-0.0012` maxDD `-0.421`
- `market_context_high->metal_24h` score `-0.2138` n `108` status `ready` deltaP `5.7871` edge `0.0418` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.5758` n `135` status `ready` deltaP `1.2298` edge `-0.0004` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7585` n `123` status `ready` deltaP `4.8272` edge `-0.0122` maxDD `-1.7114`
- `market_context_high->fx_4h` score `-0.8492` n `123` status `ready` deltaP `3.0996` edge `0.0018` maxDD `-0.8401`
- `market_context_high->metal_4h` score `-1.3198` n `123` status `ready` deltaP `-3.3536` edge `-0.0129` maxDD `-2.3824`
- `market_context_high->index_1h` score `-1.3212` n `135` status `ready` deltaP `-4.3735` edge `-0.0061` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-1.9328` n `135` status `ready` deltaP `-5.9736` edge `-0.0142` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.1663` n `123` status `ready` deltaP `-10.2642` edge `-0.0044` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.2139` n `108` status `ready` deltaP `-14.5834` edge `-0.0345` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.7797` n `108` status `ready` deltaP `-0.5208` edge `-0.0917` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.6908` n `123` status `ready` deltaP `2.185` edge `-0.1804` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.9236` n `135` status `ready` deltaP `-9.8891` edge `-0.0646` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0076` n `108` status `ready` deltaP `-3.125` edge `-0.0187` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-5.1863` n `123` status `ready` deltaP `-14.8374` edge `-0.0752` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.2023` n `135` status `ready` deltaP `-8.2424` edge `-0.1118` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.3674` n `135` status `ready` deltaP `-10.0233` edge `-0.1409` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.7728` n `123` status `ready` deltaP `-2.3374` edge `-0.1974` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.8165` n `108` status `ready` deltaP `-15.3935` edge `-0.3683` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.2421` n `108` status `ready` deltaP `-26.2731` edge `-1.5199` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
