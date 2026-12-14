# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T17:22:44.904430+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `903.7333` n `48` status `ready` deltaP `3.6458` edge `75.2868` maxDD `0.0`
- `news_risk_high->unknown_4h` score `759.3528` n `39` status `ready` deltaP `1.6065` edge `63.2759` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `394.8191` n `48` status `ready` deltaP `9.2988` edge `32.8396` maxDD `0.0`
- `news_risk_high->unknown_24h` score `226.5822` n `37` status `ready` deltaP `-4.4623` edge `18.9213` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `164.3773` n `48` status `ready` deltaP `2.9192` edge `13.6857` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.2133` n `48` status `ready` deltaP `32.2917` edge `1.1185` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.4224` n `48` status `ready` deltaP `28.125` edge `1.1063` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `6.9398` n `37` status `ready` deltaP `40.4561` edge `0.3251` maxDD `-0.3194`
- `market_context_high->crypto_major_24h` score `6.6953` n `48` status `ready` deltaP `19.7916` edge `0.8047` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.5096` n `48` status `ready` deltaP `30.5894` edge `0.0265` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1641` n `48` status `ready` deltaP `30.2083` edge `0.1006` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1467` n `48` status `ready` deltaP `23.2639` edge `0.1744` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0389` n `48` status `ready` deltaP `18.4451` edge `0.0692` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.6803` n `39` status `ready` deltaP `21.49` edge `0.0309` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.3955` n `48` status `ready` deltaP `19.2709` edge `0.025` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.3021` n `48` status `ready` deltaP `13.7101` edge `0.0597` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.9659` n `39` status `ready` deltaP `16.4869` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8753` n `39` status `ready` deltaP `16.014` edge `0.0386` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.845` n `48` status `ready` deltaP `6.504` edge `0.1135` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6945` n `48` status `ready` deltaP `15.9306` edge `0.0046` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
