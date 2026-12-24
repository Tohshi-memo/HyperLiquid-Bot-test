# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T08:22:29.760919+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10575`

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

- `market_context_high->metal_24h` score `-0.0342` n `116` status `ready` deltaP `8.6865` edge `0.0455` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3925` n `145` status `ready` deltaP `4.3062` edge `0.0026` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6883` n `145` status `ready` deltaP `-1.4247` edge `-0.0039` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.7004` n `145` status `ready` deltaP `-0.5854` edge `-0.0026` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-1.0026` n `144` status `ready` deltaP `0.4065` edge `0.0027` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.2266` n `144` status `ready` deltaP `5.0305` edge `-0.0069` maxDD `-2.6413`
- `market_context_high->index_4h` score `-1.5798` n `144` status `ready` deltaP `-4.2683` edge `0.0045` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.7216` n `145` status `ready` deltaP `-3.6486` edge `-0.0121` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.7767` n `144` status `ready` deltaP `-1.9139` edge `-0.001` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.886` n `116` status `ready` deltaP `-10.7519` edge `-0.018` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.6841` n `144` status `ready` deltaP `6.6057` edge `-0.0808` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.0411` n `144` status `ready` deltaP `5.149` edge `-0.0728` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.439` n `145` status `ready` deltaP `-6.6374` edge `-0.0459` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-3.4567` n `144` status `ready` deltaP `-7.063` edge `0.0171` maxDD `-12.646`
- `market_context_high->commodity_24h` score `-3.4644` n `116` status `ready` deltaP `0.1616` edge `-0.0797` maxDD `-11.1392`
- `market_context_high->fx_24h` score `-4.4304` n `116` status `ready` deltaP `-6.3099` edge `-0.0253` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6771` n `145` status `ready` deltaP `-5.3221` edge `-0.0875` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.7678` n `145` status `ready` deltaP `-6.8191` edge `-0.1123` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.4861` n `116` status `ready` deltaP `-11.2428` edge `-0.2254` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-35.0328` n `116` status `ready` deltaP `-23.7668` edge `-1.3525` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
