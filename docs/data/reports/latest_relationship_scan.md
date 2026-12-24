# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T10:07:33.496052+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10547`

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

- `market_context_high->metal_24h` score `-0.1503` n `116` status `ready` deltaP `7.8185` edge `0.0364` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3722` n `145` status `ready` deltaP `4.6056` edge `0.0032` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6447` n `145` status `ready` deltaP `-0.6762` edge `-0.0033` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.6609` n `145` status `ready` deltaP `-0.1363` edge `-0.0023` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-0.9832` n `145` status `ready` deltaP `0.5845` edge `0.004` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1854` n `145` status `ready` deltaP `5.6003` edge `-0.0052` maxDD `-2.8067`
- `market_context_high->index_4h` score `-1.521` n `145` status `ready` deltaP `-3.6985` edge `0.0056` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.6653` n `145` status `ready` deltaP `-3.0498` edge `-0.0114` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8063` n `145` status `ready` deltaP `-2.254` edge `-0.0012` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.875` n `116` status `ready` deltaP `-10.7519` edge `-0.0166` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.5966` n `145` status `ready` deltaP `6.8787` edge `-0.0714` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-2.9886` n `145` status `ready` deltaP `5.4699` edge `-0.0682` maxDD `-22.1134`
- `market_context_high->equity_4h` score `-3.2983` n `145` status `ready` deltaP `-6.6894` edge `0.027` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-3.4012` n `145` status `ready` deltaP `-6.7871` edge `-0.0423` maxDD `-10.3376`
- `market_context_high->commodity_24h` score `-3.4176` n `116` status `ready` deltaP `0.1616` edge `-0.0758` maxDD `-11.1392`
- `market_context_high->fx_24h` score `-4.428` n `116` status `ready` deltaP `-6.3099` edge `-0.0251` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6951` n `145` status `ready` deltaP `-5.3221` edge `-0.089` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.8493` n `145` status `ready` deltaP `-7.2682` edge `-0.1161` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.5313` n `116` status `ready` deltaP `-11.2428` edge `-0.2327` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.5236` n `116` status `ready` deltaP `-24.982` edge `-1.3853` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
