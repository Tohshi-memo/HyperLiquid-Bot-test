# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T18:37:43.655526+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8575`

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

- `market_context_high->metal_24h` score `-0.146` n `107` status `ready` deltaP `6.3701` edge `0.0375` maxDD `-2.3709`
- `market_context_high->fx_1h` score `-0.4009` n `115` status `ready` deltaP `1.9318` edge `-0.0027` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6376` n `115` status `ready` deltaP `-3.5498` edge `-0.0078` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8329` n `109` status `ready` deltaP `2.4404` edge `0.0027` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9415` n `109` status `ready` deltaP `5.6836` edge `-0.0154` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0692` n `115` status `ready` deltaP `-0.7055` edge `-0.0051` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1409` n `109` status `ready` deltaP `4.741` edge `0.0006` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3261` n `115` status `ready` deltaP `-7.8118` edge `-0.0069` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.3728` n `109` status `ready` deltaP `-9.9239` edge `-0.0061` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2538` n `115` status `ready` deltaP `-5.7732` edge `-0.0838` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.0124` n `109` status `ready` deltaP `-13.7489` edge `-0.0977` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.3681` n `107` status `ready` deltaP `-4.8773` edge `-0.1483` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.4578` n `107` status `ready` deltaP `2.9822` edge `-0.0055` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.7525` n `109` status `ready` deltaP `-1.379` edge `-0.1642` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.8328` n `115` status `ready` deltaP `-14.4624` edge `-0.078` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.239` n `115` status `ready` deltaP `-8.5603` edge `-0.0918` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.551` n `107` status `ready` deltaP `-21.7403` edge `-0.0822` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.5921` n `109` status `ready` deltaP `2.4516` edge `-0.1405` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.6685` n `107` status `ready` deltaP `-25.8258` edge `-0.9321` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.9385` n `107` status `ready` deltaP `-21.1465` edge `-1.2728` maxDD `-91.9081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
