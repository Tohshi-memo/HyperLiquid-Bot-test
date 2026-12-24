# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T00:07:29.270756+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10125`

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

- `market_context_high->metal_24h` score `-0.1129` n `109` status `ready` deltaP `6.2883` edge `0.0514` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4753` n `141` status `ready` deltaP `2.9239` edge `0.0012` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7383` n `141` status `ready` deltaP `-2.2221` edge `-0.005` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-0.9904` n `134` status `ready` deltaP `0.851` edge `0.0013` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.0573` n `134` status `ready` deltaP `6.3228` edge `-0.0095` maxDD `-1.9944`
- `market_context_high->fx_4h` score `-1.5237` n `134` status `ready` deltaP `0.6098` edge `0.001` maxDD `-0.8964`
- `market_context_high->index_4h` score `-1.788` n `134` status `ready` deltaP `-6.5549` edge `0.0024` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9206` n `141` status `ready` deltaP `-5.6111` edge `-0.0156` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.1453` n `109` status `ready` deltaP `-14.0737` edge `-0.0291` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.6267` n `109` status `ready` deltaP `0.8792` edge `-0.0785` maxDD `-6.0335`
- `market_context_high->crypto_major_4h` score `-3.2782` n `134` status `ready` deltaP `3.9407` edge `-0.1392` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.6854` n `141` status `ready` deltaP `-8.2027` edge `-0.056` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-4.0525` n `134` status `ready` deltaP `-9.9654` edge `-0.0132` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.0568` n `109` status `ready` deltaP `-3.4563` edge `-0.0203` maxDD `-4.9115`
- `market_context_high->crypto_alt_1h` score `-4.9658` n `141` status `ready` deltaP `-6.9658` edge `-0.1006` maxDD `-14.6755`
- `market_context_high->crypto_alt_4h` score `-5.9441` n `134` status `ready` deltaP `0.7463` edge `-0.1489` maxDD `-22.1134`
- `market_context_high->crypto_major_1h` score `-6.1282` n `141` status `ready` deltaP `-8.6837` edge `-0.1299` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-7.3424` n `109` status `ready` deltaP `-14.8413` edge `-0.3112` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-35.5065` n `109` status `ready` deltaP `-24.5588` edge `-1.3867` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
