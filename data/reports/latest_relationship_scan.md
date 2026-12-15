# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T18:22:29.142118+00:00`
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

- `news_risk_high->unknown_4h` score `744.2231` n `39` status `ready` deltaP `2.5211` edge `62.009` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `722.0315` n `48` status `ready` deltaP `4.5139` edge `60.1392` maxDD `0.0`
- `market_context_high->unknown_4h` score `379.6895` n `48` status `ready` deltaP `10.2134` edge `31.5727` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.2372` n `48` status `ready` deltaP `3.6677` edge `13.8357` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.4351` n `48` status `ready` deltaP `40.7986` edge `1.6636` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.0974` n `48` status `ready` deltaP `32.118` edge `1.5433` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.4041` n `48` status `ready` deltaP `36.8055` edge `1.4307` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0797` n `39` status `ready` deltaP `45.3259` edge `0.3753` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9653` n `48` status `ready` deltaP `39.9306` edge `0.1385` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.581` n `48` status `ready` deltaP `11.8394` edge `0.2226` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4903` n `48` status `ready` deltaP `23.4375` edge `0.2173` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3818` n `48` status `ready` deltaP `29.2174` edge `0.025` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.0084` n `48` status `ready` deltaP `24.6528` edge `0.0402` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8435` n `48` status `ready` deltaP `16.7683` edge `0.0641` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.8417` n `48` status `ready` deltaP `16.4047` edge `0.0867` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4849` n `39` status `ready` deltaP `19.8132` edge `0.0258` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1408` n `39` status `ready` deltaP `19.2152` edge `0.0513` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `1.1136` n `48` status `ready` deltaP `3.2521` edge `0.3866` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8382` n `39` status `ready` deltaP `15.1149` edge `0.0037` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6112` n `48` status `ready` deltaP `14.4336` edge `0.0039` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
