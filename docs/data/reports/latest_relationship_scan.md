# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T15:37:29.869350+00:00`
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

- `market_context_high->unknown_24h` score `902.4013` n `48` status `ready` deltaP `3.6458` edge `75.1758` maxDD `0.0`
- `news_risk_high->unknown_4h` score `758.0908` n `39` status `ready` deltaP `0.9967` edge `63.1748` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `416.7936` n `33` status `ready` deltaP `-5.4451` edge `34.7788` maxDD `-0.1095`
- `market_context_high->unknown_4h` score `393.5571` n `48` status `ready` deltaP `8.689` edge `32.7385` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.9513` n `48` status `ready` deltaP `2.9192` edge `13.9002` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.9752` n `48` status `ready` deltaP `31.25` edge `1.1056` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.0283` n `48` status `ready` deltaP `27.4305` edge `1.0604` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `7.8613` n `33` status `ready` deltaP `47.4274` edge `0.3485` maxDD `-0.0993`
- `market_context_high->crypto_major_24h` score `6.8279` n `48` status `ready` deltaP `19.7916` edge `0.8217` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.4268` n `48` status `ready` deltaP `29.6748` edge `0.0257` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.121` n `48` status `ready` deltaP `29.5139` edge `0.0997` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0835` n `48` status `ready` deltaP `23.2639` edge `0.1663` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9263` n `48` status `ready` deltaP `17.6829` edge `0.0649` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5677` n `39` status `ready` deltaP `20.7278` edge `0.0266` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2781` n `48` status `ready` deltaP `13.4107` edge `0.0597` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.267` n `48` status `ready` deltaP `18.0556` edge `0.0224` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9049` n `39` status `ready` deltaP `16.014` edge `0.0424` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8831` n `39` status `ready` deltaP `15.5723` edge `0.0044` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.8042` n `48` status `ready` deltaP `6.504` edge `0.1101` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6704` n `48` status `ready` deltaP `15.4815` edge `0.0045` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
