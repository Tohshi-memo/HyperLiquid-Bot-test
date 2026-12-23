# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T06:52:40.862097+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.0922` n `109` status `ready` deltaP `8.7427` edge `0.0335` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7382` n `123` status `ready` deltaP `-4.6212` edge `-0.0083` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8992` n `123` status `ready` deltaP `2.185` edge `-0.0181` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2317` n `123` status `ready` deltaP `-2.2674` edge `-0.0059` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.2776` n `123` status `ready` deltaP `3.4553` edge `0.0008` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5622` n `123` status `ready` deltaP `-12.0427` edge `-0.0123` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8966` n `123` status `ready` deltaP `-11.4247` edge `-0.0113` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3045` n `123` status `ready` deltaP `-4.1666` edge `-0.0218` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.8701` n `109` status `ready` deltaP `-4.1571` edge `-0.1116` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3986` n `123` status `ready` deltaP `-9.1999` edge `-0.1268` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5363` n `109` status `ready` deltaP `-14.2473` edge `-0.0476` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9035` n `123` status `ready` deltaP `-15.0915` edge `-0.1382` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0326` n `109` status `ready` deltaP `-2.7619` edge `-0.0151` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0433` n `123` status `ready` deltaP `-17.6062` edge `-0.1075` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.5402` n `123` status `ready` deltaP `-11.8738` edge `-0.1569` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.421` n `123` status `ready` deltaP `-4.37` edge `-0.2379` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.4262` n `123` status `ready` deltaP `-1.8293` edge `-0.2648` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.4496` n `109` status `ready` deltaP `-18.2642` edge `-0.5476` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.7944` n `109` status `ready` deltaP `-26.072` edge `-1.5965` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
