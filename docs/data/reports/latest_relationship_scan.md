# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T06:22:30.443505+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8374`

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

- `market_context_high->metal_24h` score `0.1493` n `103` status `ready` deltaP `8.1564` edge `0.0492` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2763` n `109` status `ready` deltaP `9.7995` edge `0.0126` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3901` n `109` status `ready` deltaP `-0.9078` edge `0.0025` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.403` n `109` status `ready` deltaP `1.8252` edge `-0.0027` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5478` n `109` status `ready` deltaP `0.927` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8386` n `109` status `ready` deltaP `-7.61` edge `-0.0059` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9906` n `109` status `ready` deltaP `0.3063` edge `-0.0033` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3091` n `109` status `ready` deltaP `2.7593` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4313` n `109` status `ready` deltaP `-10.8386` edge `-0.0075` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8316` n `109` status `ready` deltaP `-4.1284` edge `-0.0724` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.9498` n `103` status `ready` deltaP `-3.7975` edge `-0.1248` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.2944` n `109` status `ready` deltaP `-14.1048` edge `-0.0678` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4478` n `109` status `ready` deltaP `-7.0112` edge `-0.0872` maxDD `-7.937`
- `market_context_high->equity_4h` score `-3.4975` n `109` status `ready` deltaP `-16.4928` edge `-0.1416` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5805` n `103` status `ready` deltaP `2.0041` edge `-0.0092` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.3637` n `109` status `ready` deltaP `-4.7326` edge `-0.2202` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5669` n `103` status `ready` deltaP `-20.83` edge `-0.0896` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.816` n `109` status `ready` deltaP `-1.207` edge `-0.2181` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.8638` n `103` status `ready` deltaP `-22.7059` edge `-1.2942` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-21.9827` n `103` status `ready` deltaP `-32.1788` edge `-1.0826` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
