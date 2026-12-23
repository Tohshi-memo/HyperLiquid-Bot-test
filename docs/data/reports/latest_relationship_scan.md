# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T14:07:30.970539+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.281` n `116` status `ready` deltaP `2.9579` edge `-0.0012` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.4065` n `102` status `ready` deltaP `5.4534` edge `0.011` maxDD `-2.9576`
- `market_context_high->fx_4h` score `-0.7925` n `116` status `ready` deltaP `4.0054` edge `0.002` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.8029` n `116` status `ready` deltaP `-5.2499` edge `-0.0124` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8395` n `116` status `ready` deltaP `3.2432` edge `-0.0175` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3109` n `116` status `ready` deltaP `-2.9579` edge `-0.0079` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.669` n `116` status `ready` deltaP `-13.8562` edge `-0.0139` maxDD `-0.9491`
- `market_context_high->commodity_24h` score `-1.6935` n `102` status `ready` deltaP `-2.2876` edge `-0.102` maxDD `-2.3222`
- `market_context_high->index_1h` score `-1.9256` n `116` status `ready` deltaP `-11.7696` edge `-0.0116` maxDD `-0.9654`
- `market_context_high->fx_24h` score `-2.4524` n `102` status `ready` deltaP `-1.0008` edge `-0.0133` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5195` n `116` status `ready` deltaP `-6.9018` edge `-0.03` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.5718` n `102` status `ready` deltaP `-17.8513` edge `-0.0586` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2336` n `116` status `ready` deltaP `-17.809` edge `-0.1624` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.3675` n `116` status `ready` deltaP `-1.4824` edge `-0.2427` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1631` n `116` status `ready` deltaP `-17.9486` edge `-0.1152` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.5373` n `116` status `ready` deltaP `-11.3927` edge `-0.1379` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.6746` n `116` status `ready` deltaP `-13.2666` edge `-0.1688` maxDD `-14.9178`
- `market_context_high->crypto_alt_4h` score `-7.6246` n `116` status `ready` deltaP `-5.8347` edge `-0.2451` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-10.0389` n `102` status `ready` deltaP `-18.4743` edge `-0.6291` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.8409` n `102` status `ready` deltaP `-31.4236` edge `-1.8688` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
