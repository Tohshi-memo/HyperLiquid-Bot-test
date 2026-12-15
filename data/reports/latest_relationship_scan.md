# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T23:52:39.246157+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8607`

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

- `news_risk_high->unknown_4h` score `748.2065` n `39` status `ready` deltaP `2.0638` edge `62.344` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `721.7197` n `48` status `ready` deltaP `4.8611` edge `60.1109` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.6729` n `48` status `ready` deltaP `9.7561` edge `31.9077` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.1256` n `48` status `ready` deltaP `3.518` edge `14.3274` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9091` n `48` status `ready` deltaP `42.0139` edge `1.695` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.3629` n `48` status `ready` deltaP `35.5902` edge `1.6824` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.5044` n `48` status `ready` deltaP `40.625` edge `1.5463` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1218` n `39` status `ready` deltaP `45.3259` edge `0.3807` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2339` n `48` status `ready` deltaP `43.0556` edge `0.1521` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.472` n `48` status `ready` deltaP `30.2845` edge `0.0254` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4488` n `48` status `ready` deltaP `22.743` edge `0.2166` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.0513` n `48` status `ready` deltaP `9.5528` edge `0.1937` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9448` n `48` status `ready` deltaP `24.6528` edge `0.0349` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7817` n `48` status `ready` deltaP `16.1053` edge `0.0837` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.7693` n `48` status `ready` deltaP `16.0061` edge `0.063` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.4107` n `39` status `ready` deltaP `19.051` edge `0.0247` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0293` n `39` status `ready` deltaP `17.3859` edge `0.0492` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9283` n `39` status `ready` deltaP `16.182` edge `0.0041` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7884` n `48` status `ready` deltaP `1.4228` edge `0.3571` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6462` n `48` status `ready` deltaP `15.0324` edge `0.0044` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
