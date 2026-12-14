# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T19:52:30.848422+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9261`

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

- `market_context_high->unknown_24h` score `904.2237` n `48` status `ready` deltaP `4.1667` edge `75.3242` maxDD `0.0`
- `news_risk_high->unknown_4h` score `755.5687` n `39` status `ready` deltaP `2.2162` edge `62.9565` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `391.0351` n `48` status `ready` deltaP `9.9085` edge `32.5202` maxDD `0.0`
- `market_context_high->unknown_1h` score `158.4145` n `48` status `ready` deltaP `3.0689` edge `13.1878` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `145.7435` n `39` status `ready` deltaP `-3.5256` edge `12.1785` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.8802` n `48` status `ready` deltaP `34.0278` edge `1.1625` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.2802` n `48` status `ready` deltaP `29.8611` edge `1.2047` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.8765` n `48` status `ready` deltaP `20.4861` edge `0.8233` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1555` n `39` status `ready` deltaP `36.2981` edge `0.317` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6045` n `48` status `ready` deltaP `31.6565` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.2856` n `48` status `ready` deltaP `31.9444` edge `0.1046` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2786` n `48` status `ready` deltaP `23.6111` edge `0.189` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.264` n `48` status `ready` deltaP `19.9695` edge `0.0778` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.9054` n `39` status `ready` deltaP `23.0144` edge `0.0395` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.5859` n `48` status `ready` deltaP `21.007` edge `0.0293` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4172` n `48` status `ready` deltaP `14.3089` edge `0.0653` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.2136` n `48` status `ready` deltaP `7.5711` edge `0.1371` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8163` n `39` status `ready` deltaP `15.4042` edge `0.0351` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
