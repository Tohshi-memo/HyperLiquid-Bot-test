# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T15:52:41.486296+00:00`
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

- `market_context_high->unknown_24h` score `902.5813` n `48` status `ready` deltaP `3.6458` edge `75.1908` maxDD `0.0`
- `news_risk_high->unknown_4h` score `758.1136` n `39` status `ready` deltaP `0.9967` edge `63.1767` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `393.5799` n `48` status `ready` deltaP `8.689` edge `32.7404` maxDD `0.0`
- `news_risk_high->unknown_24h` score `364.687` n `34` status `ready` deltaP `-5.1777` edge `30.4348` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `166.9573` n `48` status `ready` deltaP `2.9192` edge `13.9007` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.0071` n `48` status `ready` deltaP `31.4236` edge `1.1071` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.065` n `48` status `ready` deltaP `27.4305` edge `1.0651` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `7.8363` n `34` status `ready` deltaP `47.6103` edge `0.3452` maxDD `-0.0993`
- `market_context_high->crypto_major_24h` score `6.8123` n `48` status `ready` deltaP `19.7916` edge `0.8197` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.4402` n `48` status `ready` deltaP `29.8272` edge `0.0258` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.121` n `48` status `ready` deltaP `29.5139` edge `0.0997` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0913` n `48` status `ready` deltaP `23.2639` edge `0.1673` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9287` n `48` status `ready` deltaP `17.6829` edge `0.0651` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5701` n `39` status `ready` deltaP `20.7278` edge `0.0268` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2949` n `48` status `ready` deltaP `13.5604` edge `0.0601` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2845` n `48` status `ready` deltaP `18.2292` edge `0.0227` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9002` n `39` status `ready` deltaP `16.014` edge `0.0418` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8965` n `39` status `ready` deltaP `15.7247` edge `0.0045` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.8042` n `48` status `ready` deltaP `6.504` edge `0.1101` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6789` n `48` status `ready` deltaP `15.6312` edge `0.0046` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
