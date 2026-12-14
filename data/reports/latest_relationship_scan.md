# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T14:52:28.500538+00:00`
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

- `market_context_high->unknown_24h` score `890.4037` n `48` status `ready` deltaP `3.6458` edge `74.176` maxDD `0.0`
- `news_risk_high->unknown_4h` score `736.5508` n `39` status `ready` deltaP `0.9967` edge `61.3798` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `582.4072` n `30` status `ready` deltaP `-6.3542` edge `48.586` maxDD `-0.1095`
- `market_context_high->unknown_4h` score `372.0171` n `48` status `ready` deltaP `8.689` edge `30.9435` maxDD `0.0`
- `market_context_high->unknown_1h` score `152.2885` n `48` status `ready` deltaP `2.9192` edge `12.6783` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.7991` n `48` status `ready` deltaP `30.7292` edge `1.0944` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.8489` n `48` status `ready` deltaP `27.4305` edge `1.0374` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `7.9152` n `30` status `ready` deltaP `46.7361` edge `0.3576` maxDD `-0.0993`
- `market_context_high->crypto_major_24h` score `6.8158` n `48` status `ready` deltaP `19.618` edge `0.8213` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.383` n `48` status `ready` deltaP `29.2174` edge `0.0251` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1179` n `48` status `ready` deltaP `29.5139` edge `0.0993` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0526` n `48` status `ready` deltaP `23.0902` edge `0.1635` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9445` n `48` status `ready` deltaP `17.8354` edge `0.0654` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5859` n `39` status `ready` deltaP `20.8803` edge `0.0271` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.2122` n `48` status `ready` deltaP `17.5348` edge `0.0213` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.2074` n `48` status `ready` deltaP `13.261` edge `0.0548` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9135` n `39` status `ready` deltaP `16.014` edge `0.0435` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8394` n `39` status `ready` deltaP `15.1149` edge `0.0038` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7476` n `48` status `ready` deltaP `6.3516` edge `0.1064` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6447` n `48` status `ready` deltaP `15.0324` edge `0.0042` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
