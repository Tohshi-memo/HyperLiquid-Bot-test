# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T03:07:26.156561+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->metal_24h` score `-0.4074` n `109` status `ready` deltaP `6.1385` edge `0.0246` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4374` n `123` status `ready` deltaP `1.5396` edge `-0.0022` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7483` n `123` status `ready` deltaP `-4.7709` edge `-0.0086` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8691` n `115` status `ready` deltaP `5.8391` edge `-0.0104` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9587` n `115` status `ready` deltaP `6.6741` edge `0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.312` n `123` status `ready` deltaP `-3.0159` edge `-0.0076` maxDD `-1.1966`
- `market_context_high->metal_4h` score `-1.7443` n `115` status `ready` deltaP `-1.4567` edge `-0.0099` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.9014` n `123` status `ready` deltaP `-11.4247` edge `-0.0117` maxDD `-0.9799`
- `market_context_high->index_4h` score `-2.0968` n `115` status `ready` deltaP `-9.5984` edge `-0.007` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-3.0273` n `109` status `ready` deltaP `-4.1571` edge `-0.1247` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1195` n `115` status `ready` deltaP `-14.0536` edge `-0.1094` maxDD `-7.748`
- `market_context_high->crypto_alt_1h` score `-3.3628` n `123` status `ready` deltaP `-8.7508` edge `-0.1252` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.8599` n `109` status `ready` deltaP `-16.8515` edge `-0.0572` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9012` n `109` status `ready` deltaP `-1.7202` edge `-0.0111` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.1985` n `115` status `ready` deltaP `1.8863` edge `-0.209` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.2088` n `123` status `ready` deltaP `-18.5044` edge `-0.1153` maxDD `-10.2987`
- `market_context_high->crypto_alt_4h` score `-6.1376` n `115` status `ready` deltaP `-1.1068` edge `-0.1954` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.5641` n `123` status `ready` deltaP `-12.1732` edge `-0.1569` maxDD `-15.7166`
- `market_context_high->equity_24h` score `-16.2239` n `109` status `ready` deltaP `-20.8684` edge `-0.6781` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4239` n `109` status `ready` deltaP `-26.072` edge `-1.549` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
