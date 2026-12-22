# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T03:07:39.989313+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->metal_24h` score `-0.1403` n `103` status `ready` deltaP `6.2466` edge `0.0378` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3612` n `109` status `ready` deltaP `9.0373` edge `0.0106` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4384` n `109` status `ready` deltaP `-1.6563` edge `0.0013` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5048` n `109` status `ready` deltaP `0.6276` edge `-0.0032` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5953` n `109` status `ready` deltaP `0.3282` edge `-0.0032` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8915` n `109` status `ready` deltaP `-8.5082` edge `-0.0067` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1326` n `109` status `ready` deltaP `-1.523` edge `-0.0093` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3029` n `109` status `ready` deltaP `2.9118` edge `-0.0007` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5577` n `109` status `ready` deltaP `-12.8203` edge `-0.0105` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8574` n `109` status `ready` deltaP `-3.9787` edge `-0.0767` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8633` n `103` status `ready` deltaP `-2.9295` edge `-0.1195` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.4203` n `109` status `ready` deltaP `-6.4124` edge `-0.0889` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4946` n `109` status `ready` deltaP `-15.3024` edge `-0.0765` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.6328` n `103` status `ready` deltaP `1.8305` edge `-0.0124` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8026` n `109` status `ready` deltaP `-18.4745` edge `-0.1675` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1936` n `109` status `ready` deltaP `-3.6656` edge `-0.2055` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6827` n `103` status `ready` deltaP `-21.8716` edge `-0.0923` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.387` n `109` status `ready` deltaP `0.165` edge `-0.1915` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3386` n `103` status `ready` deltaP `-24.4421` edge `-1.3435` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.6201` n `103` status `ready` deltaP `-33.7413` edge `-1.1253` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
