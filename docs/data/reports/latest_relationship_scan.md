# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T15:22:32.726404+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12806`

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

- `news_risk_high->unknown_24h` score `1075.2671` n `32` status `ready` deltaP `9.3588` edge `89.5432` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8969` n `74` status `ready` deltaP `-3.2084` edge `1.7904` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5081` n `32` status `ready` deltaP `41.9302` edge `0.1084` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2741` n `32` status `ready` deltaP `42.9809` edge `-0.0137` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6051` n `32` status `ready` deltaP `32.8964` edge `0.0231` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7705` n `71` status `ready` deltaP `21.3307` edge `-0.0002` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.3682` n `71` status `ready` deltaP `15.246` edge `0.0035` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_24h` score `0.0172` n `131` status `ready` deltaP `12.9176` edge `0.0316` maxDD `-1.2412`
- `market_context_high->metal_24h` score `-0.0738` n `131` status `ready` deltaP `5.5763` edge `0.0603` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2469` n `74` status `ready` deltaP `-0.4572` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2905` n `74` status `ready` deltaP `4.8026` edge `0.0293` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3189` n `132` status `ready` deltaP `4.7405` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.438` n `132` status `ready` deltaP `2.2455` edge `0.0009` maxDD `-0.762`
- `market_context_high->equity_24h` score `-0.4538` n `131` status `ready` deltaP `8.8282` edge `0.338` maxDD `-19.7356`
- `market_context_high->commodity_4h` score `-0.5262` n `131` status `ready` deltaP `9.8329` edge `-0.0021` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6605` n `74` status `ready` deltaP `1.9583` edge `-0.0027` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7517` n `132` status `ready` deltaP `-1.3655` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->index_4h` score `-0.7795` n `131` status `ready` deltaP `-0.5341` edge `0.0099` maxDD `-0.8357`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
