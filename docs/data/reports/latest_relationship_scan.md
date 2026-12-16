# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T05:07:29.865469+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8553`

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

- `market_context_high->unknown_24h` score `809.5969` n `44` status `ready` deltaP `4.8611` edge `67.434` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.1305` n `39` status `ready` deltaP `2.0638` edge `62.671` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `411.9329` n `44` status `ready` deltaP `9.7561` edge `34.2627` maxDD `0.0`
- `market_context_high->unknown_1h` score `208.5903` n `44` status `ready` deltaP `2.3816` edge `17.3737` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.0839` n `44` status `ready` deltaP `40.3094` edge `1.6376` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.7498` n `44` status `ready` deltaP `35.5903` edge `1.6038` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.2691` n `44` status `ready` deltaP `41.935` edge `1.5074` maxDD `-5.197`
- `news_risk_high->unknown_24h` score `10.5375` n `39` status `ready` deltaP `-2.8312` edge `0.9067` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.9636` n `39` status `ready` deltaP `43.5898` edge `0.372` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3054` n `44` status `ready` deltaP `44.1761` edge `0.1538` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.3292` n `44` status `ready` deltaP `21.5078` edge `0.0729` maxDD `-0.108`
- `market_context_high->metal_24h` score `2.3015` n `44` status `ready` deltaP `20.0915` edge `0.2154` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.2846` n `44` status `ready` deltaP `28.617` edge `0.0209` maxDD `-0.0372`
- `market_context_high->crypto_alt_1h` score `1.9747` n `44` status `ready` deltaP `17.828` edge `0.0883` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6083` n `39` status `ready` deltaP `20.5754` edge `0.031` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.0035` n `44` status `ready` deltaP `21.2753` edge `0.024` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8945` n `39` status `ready` deltaP `16.0296` edge `0.0023` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8928` n `39` status `ready` deltaP `15.5566` edge `0.0439` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.7035` n `44` status `ready` deltaP `16.2085` edge `0.0039` maxDD `-0.0747`
- `market_context_high->crypto_alt_4h` score `0.6225` n `44` status `ready` deltaP `4.2822` edge `0.1377` maxDD `-3.5821`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
