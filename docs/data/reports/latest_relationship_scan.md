# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T18:22:33.850636+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8563`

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

- `market_context_high->metal_24h` score `-0.0467` n `106` status `ready` deltaP `6.8462` edge `0.0416` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4009` n `115` status `ready` deltaP `1.9318` edge `-0.0027` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6376` n `115` status `ready` deltaP `-3.5498` edge `-0.0078` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8337` n `109` status `ready` deltaP `2.4404` edge `0.0026` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9427` n `109` status `ready` deltaP `5.6836` edge `-0.0155` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0704` n `115` status `ready` deltaP `-0.7055` edge `-0.0052` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1421` n `109` status `ready` deltaP `4.741` edge `0.0005` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3249` n `115` status `ready` deltaP `-7.8118` edge `-0.0068` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.372` n `109` status `ready` deltaP `-9.9239` edge `-0.006` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2624` n `115` status `ready` deltaP `-5.7732` edge `-0.0849` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.0117` n `109` status `ready` deltaP `-13.7489` edge `-0.0976` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.4853` n `106` status `ready` deltaP `-5.2476` edge `-0.1556` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.5053` n `106` status `ready` deltaP `2.5387` edge `-0.0065` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.7799` n `109` status `ready` deltaP `-1.5314` edge `-0.1667` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.8256` n `115` status `ready` deltaP `-14.4624` edge `-0.0774` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.251` n `115` status `ready` deltaP `-8.5603` edge `-0.0928` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.5087` n `106` status `ready` deltaP `-21.4819` edge `-0.0804` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.6319` n `109` status `ready` deltaP `2.2991` edge `-0.1428` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.3735` n `106` status `ready` deltaP `-25.6028` edge `-0.909` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.8733` n `106` status `ready` deltaP `-20.9349` edge `-1.2726` maxDD `-91.702`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
