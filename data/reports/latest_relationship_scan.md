# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T13:07:34.071233+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `747.6817` n `39` status `ready` deltaP `2.6736` edge `62.2962` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `722.3099` n `48` status `ready` deltaP `4.5139` edge `60.1624` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.1481` n `48` status `ready` deltaP `10.3659` edge `31.8599` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.5165` n `48` status `ready` deltaP `2.9192` edge `13.6973` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.7017` n `48` status `ready` deltaP `38.5417` edge `1.5342` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.4513` n `48` status `ready` deltaP `34.2014` edge `1.3259` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.8501` n `48` status `ready` deltaP `28.4722` edge `1.2795` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9835` n `39` status `ready` deltaP `44.6314` edge `0.3676` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.7069` n `48` status `ready` deltaP `36.8056` edge `0.1262` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.4689` n `48` status `ready` deltaP `11.3821` edge `0.2163` maxDD `-3.5821`
- `market_context_high->fx_4h` score `2.4074` n `48` status `ready` deltaP `29.5223` edge `0.0251` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4042` n `48` status `ready` deltaP `22.3958` edge `0.2132` maxDD `-1.6753`
- `market_context_high->fx_24h` score `2.0312` n `48` status `ready` deltaP `24.6528` edge `0.0421` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9333` n `48` status `ready` deltaP `17.5305` edge `0.0665` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7649` n `48` status `ready` deltaP `15.9556` edge `0.0833` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5747` n `39` status `ready` deltaP `20.5754` edge `0.0282` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0943` n `39` status `ready` deltaP `18.6054` edge `0.0494` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9304` n `48` status `ready` deltaP `2.4899` edge `0.3682` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8637` n `39` status `ready` deltaP `15.4198` edge `0.0038` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6415` n `48` status `ready` deltaP `15.0324` edge `0.0038` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
