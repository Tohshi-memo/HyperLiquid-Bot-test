# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T12:07:28.048751+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3974`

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

- `market_context_high->unknown_4h` score `599.4436` n `66` status `ready` deltaP `2.2958` edge `49.945` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `51.6963` n `66` status `ready` deltaP `56.2658` edge `3.9861` maxDD `-2.9213`
- `market_context_high->crypto_alt_24h` score `40.2901` n `66` status `ready` deltaP `49.5107` edge `3.1896` maxDD `-10.3063`
- `market_context_high->equity_24h` score `21.5642` n `66` status `ready` deltaP `30.9028` edge `1.591` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.3508` n `66` status `ready` deltaP `46.4339` edge `1.445` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `13.0189` n `66` status `ready` deltaP `33.3703` edge `1.0358` maxDD `-10.5355`
- `market_context_high->commodity_24h` score `8.0239` n `66` status `ready` deltaP `40.846` edge `0.4887` maxDD `-3.3879`
- `market_context_high->equity_4h` score `5.6478` n `66` status `ready` deltaP `26.6168` edge `0.3294` maxDD `-1.229`
- `market_context_high->index_24h` score `4.8491` n `66` status `ready` deltaP `31.4236` edge `0.1946` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.4856` n `66` status `ready` deltaP `8.8686` edge `0.2557` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.2676` n `66` status `ready` deltaP `13.2761` edge `0.0448` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.9054` n `66` status `ready` deltaP `5.3892` edge `0.1939` maxDD `-6.7665`
- `market_context_high->commodity_4h` score `0.4217` n `66` status `ready` deltaP `5.3538` edge `0.0757` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.4049` n `66` status `ready` deltaP `11.7674` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.0357` n `66` status `ready` deltaP `11.7008` edge `-0.0045` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.0606` n `66` status `ready` deltaP `6.791` edge `0.0031` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.3228` n `66` status `ready` deltaP `2.1684` edge `0.0037` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.8045` n `66` status `ready` deltaP `12.8788` edge `0.0268` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.8272` n `66` status `ready` deltaP `0.372` edge `0.0125` maxDD `-3.0464`
- `market_context_high->metal_4h` score `-1.9234` n `66` status `ready` deltaP `-18.8193` edge `-0.0446` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
