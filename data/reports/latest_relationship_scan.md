# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T18:07:55.505260+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8557`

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

- `market_context_high->metal_24h` score `0.0413` n `105` status `ready` deltaP `7.3314` edge `0.0457` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6376` n `115` status `ready` deltaP `-3.5498` edge `-0.0078` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8249` n `109` status `ready` deltaP `2.5928` edge `0.0027` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9585` n `109` status `ready` deltaP `5.5312` edge `-0.0158` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0848` n `115` status `ready` deltaP `-0.8552` edge `-0.0054` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1421` n `109` status `ready` deltaP `4.741` edge `0.0005` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3261` n `115` status `ready` deltaP `-7.8118` edge `-0.0069` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.3712` n `109` status `ready` deltaP `-9.9239` edge `-0.0059` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2858` n `115` status `ready` deltaP `-5.9229` edge `-0.0869` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.0148` n `109` status `ready` deltaP `-13.7489` edge `-0.098` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5538` n `105` status `ready` deltaP `2.0833` edge `-0.0075` maxDD `-5.5361`
- `market_context_high->commodity_24h` score `-3.6019` n `105` status `ready` deltaP `-5.625` edge `-0.1628` maxDD `-2.3222`
- `market_context_high->crypto_alt_4h` score `-3.812` n `109` status `ready` deltaP `-1.6838` edge `-0.1698` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.828` n `115` status `ready` deltaP `-14.4624` edge `-0.0776` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.2834` n `115` status `ready` deltaP `-8.5603` edge `-0.0955` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.4645` n `105` status `ready` deltaP `-21.2152` edge `-0.0785` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.6801` n `109` status `ready` deltaP `2.1467` edge `-0.1458` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.0502` n `105` status `ready` deltaP `-25.3721` edge `-0.8836` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.7584` n `105` status `ready` deltaP `-20.7193` edge `-1.2703` maxDD `-91.1559`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
