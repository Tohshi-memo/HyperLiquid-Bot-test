# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T05:52:29.562668+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8406`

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

- `market_context_high->metal_24h` score `0.1174` n `103` status `ready` deltaP `7.9828` edge `0.0477` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2411` n `109` status `ready` deltaP `10.1043` edge `0.0135` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3893` n `109` status `ready` deltaP `-0.9078` edge `0.0026` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4149` n `109` status `ready` deltaP `1.6755` edge `-0.0027` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5384` n `109` status `ready` deltaP `1.0767` edge `-0.0009` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8557` n `109` status `ready` deltaP `-7.9094` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0025` n `109` status `ready` deltaP `0.1538` edge `-0.0038` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4503` n `109` status `ready` deltaP `-11.1435` edge `-0.0079` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.834` n `109` status `ready` deltaP `-4.1284` edge `-0.0727` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.917` n `103` status `ready` deltaP `-3.4503` edge `-0.1229` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.3387` n `109` status `ready` deltaP `-14.4042` edge `-0.0695` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4706` n `109` status `ready` deltaP `-7.0112` edge `-0.0891` maxDD `-7.937`
- `market_context_high->equity_4h` score `-3.55` n `109` status `ready` deltaP `-16.7976` edge `-0.1463` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5829` n `103` status `ready` deltaP `2.0041` edge `-0.0094` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.388` n `109` status `ready` deltaP `-4.8851` edge `-0.2223` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5741` n `103` status `ready` deltaP `-20.83` edge `-0.0902` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.8424` n `109` status `ready` deltaP `-1.207` edge `-0.2203` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.9973` n `103` status `ready` deltaP `-23.0532` edge `-1.309` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.1377` n `103` status `ready` deltaP `-32.526` edge `-1.0932` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
