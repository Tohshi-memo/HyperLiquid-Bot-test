# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T04:07:26.946716+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8751`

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

- `market_context_high->unknown_24h` score `816.544` n `48` status `ready` deltaP `4.3403` edge `68.0164` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.6421` n `39` status `ready` deltaP `2.6736` edge `62.5429` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.1085` n `48` status `ready` deltaP `10.3659` edge `32.1066` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2249` n `48` status `ready` deltaP `3.0689` edge `13.422` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `58.0638` n `39` status `ready` deltaP `-3.352` edge `4.8707` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.7625` n `48` status `ready` deltaP `38.5417` edge `1.3726` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7204` n `48` status `ready` deltaP `34.2014` edge `1.3604` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.5833` n `48` status `ready` deltaP `24.4791` edge `1.0155` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.6874` n `39` status `ready` deltaP `42.0273` edge `0.347` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6749` n `48` status `ready` deltaP `36.8056` edge `0.1221` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6289` n `48` status `ready` deltaP `31.9613` edge `0.0273` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.5621` n `48` status `ready` deltaP `11.0772` edge `0.2261` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4955` n `48` status `ready` deltaP `23.6111` edge `0.2168` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.3894` n `48` status `ready` deltaP `21.3415` edge `0.0791` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `2.0308` n `39` status `ready` deltaP `24.3864` edge `0.0408` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.0096` n `48` status `ready` deltaP `24.6528` edge `0.0403` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7386` n `48` status `ready` deltaP `15.6562` edge `0.0831` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0853` n `39` status `ready` deltaP `17.8588` edge `0.006` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `1.0318` n `48` status `ready` deltaP `2.4899` edge `0.3812` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9852` n `39` status `ready` deltaP `17.8432` edge `0.0405` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
