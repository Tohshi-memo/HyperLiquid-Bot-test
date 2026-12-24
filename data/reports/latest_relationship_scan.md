# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T03:22:32.681380+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `0.2106` n `116` status `ready` deltaP `9.5546` edge `0.0711` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4118` n `141` status `ready` deltaP `1.5522` edge `-0.0019` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.448` n `141` status `ready` deltaP `3.373` edge `0.0017` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7095` n `141` status `ready` deltaP `-1.773` edge `-0.0043` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0192` n `141` status `ready` deltaP `-0.0033` edge `0.0033` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1238` n `141` status `ready` deltaP `5.4845` edge `-0.0062` maxDD `-2.2545`
- `market_context_high->index_4h` score `-1.7815` n `141` status `ready` deltaP `-6.3992` edge `0.0019` maxDD `-0.9491`
- `market_context_high->fx_4h` score `-1.785` n `141` status `ready` deltaP `-2.0779` edge `-0.0006` maxDD `-1.0771`
- `market_context_high->commodity_1h` score `-1.7972` n `141` status `ready` deltaP `-4.4135` edge `-0.0133` maxDD `-2.2299`
- `market_context_high->index_24h` score `-1.9055` n `116` status `ready` deltaP `-10.7519` edge `-0.0205` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.9104` n `141` status `ready` deltaP `5.7635` edge `-0.1042` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.4025` n `141` status `ready` deltaP `2.9396` edge `-0.1044` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.5512` n `141` status `ready` deltaP `-7.4542` edge `-0.0498` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.7429` n `116` status `ready` deltaP `-0.1856` edge `-0.1006` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.8957` n `141` status `ready` deltaP `-9.1301` edge `-0.0057` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.3557` n `116` status `ready` deltaP `-5.6154` edge `-0.0237` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7584` n `141` status `ready` deltaP `-5.9179` edge `-0.0903` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.971` n `141` status `ready` deltaP `-8.3843` edge `-0.1188` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.3519` n `116` status `ready` deltaP `-11.2428` edge `-0.2082` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.3212` n `116` status `ready` deltaP `-22.5515` edge `-1.3013` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
