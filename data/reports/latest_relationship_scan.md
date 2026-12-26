# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T21:22:43.464656+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12140`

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

- `news_risk_high->unknown_24h` score `1026.0168` n `32` status `ready` deltaP `8.1456` edge `85.4471` maxDD `0.0`
- `news_risk_high->unknown_1h` score `21.1081` n `74` status `ready` deltaP `-3.0587` edge `1.807` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.908` n `32` status `ready` deltaP `46.0897` edge `0.114` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.3295` n `32` status `ready` deltaP `43.6742` edge `-0.0137` maxDD `0.0`
- `market_context_high->equity_24h` score `3.2986` n `107` status `ready` deltaP `18.379` edge `0.4733` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.513` n `32` status `ready` deltaP `32.0299` edge `0.0212` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.677` n `107` status `ready` deltaP `24.0302` edge `0.0409` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2777` n `74` status `ready` deltaP `22.4538` edge `0.0` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.123` n `107` status `ready` deltaP `15.6368` edge `0.0888` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7367` n `74` status `ready` deltaP `17.2833` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.206` n `74` status `ready` deltaP `7.8168` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2433` n `125` status `ready` deltaP `5.897` edge `0.0012` maxDD `-0.7365`
- `news_risk_high->crypto_alt_1h` score `-0.2695` n `74` status `ready` deltaP `5.5511` edge `0.027` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2858` n `74` status `ready` deltaP `-1.2057` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.4919` n `125` status `ready` deltaP `4.606` edge `0.007` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.6621` n `74` status `ready` deltaP `2.2577` edge `-0.0049` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.6743` n `116` status `ready` deltaP `7.2698` edge `-0.004` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.8014` n `116` status `ready` deltaP `-1.2668` edge `0.0114` maxDD `-0.7887`
- `news_risk_high->crypto_alt_4h` score `-0.8769` n `74` status `ready` deltaP `12.6401` edge `0.0411` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
