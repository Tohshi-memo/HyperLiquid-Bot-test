# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T18:52:33.320794+00:00`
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

- `market_context_high->metal_24h` score `-0.2804` n `108` status `ready` deltaP `5.9028` edge `0.0335` maxDD `-2.6972`
- `market_context_high->fx_1h` score `-0.4009` n `115` status `ready` deltaP `1.9318` edge `-0.0027` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6384` n `115` status `ready` deltaP `-3.5498` edge `-0.0079` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8321` n `109` status `ready` deltaP `2.4404` edge `0.0028` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9257` n `109` status `ready` deltaP `5.8361` edge `-0.0151` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.068` n `115` status `ready` deltaP `-0.7055` edge `-0.005` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1421` n `109` status `ready` deltaP `4.741` edge `0.0005` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3393` n `115` status `ready` deltaP `-7.9615` edge `-0.007` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.3823` n `109` status `ready` deltaP `-10.0764` edge `-0.0063` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2499` n `115` status `ready` deltaP `-5.7732` edge `-0.0833` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.0289` n `109` status `ready` deltaP `-13.9013` edge `-0.0988` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.2586` n `108` status `ready` deltaP `-4.5139` edge `-0.1416` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.4125` n `108` status `ready` deltaP `3.4144` edge `-0.0046` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.7282` n `109` status `ready` deltaP `-1.2265` edge `-0.1621` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.858` n `115` status `ready` deltaP `-14.6121` edge `-0.0791` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.2282` n `115` status `ready` deltaP `-8.5603` edge `-0.0909` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.5902` n `108` status `ready` deltaP `-21.9907` edge `-0.0838` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.5595` n `109` status `ready` deltaP `2.604` edge `-0.1388` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.9294` n `108` status `ready` deltaP `-26.0416` edge `-0.9524` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.9906` n `108` status `ready` deltaP `-21.3542` edge `-1.2727` maxDD `-92.0063`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
