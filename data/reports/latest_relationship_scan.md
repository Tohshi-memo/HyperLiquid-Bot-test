# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T23:07:39.753635+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `900.3359` n `48` status `ready` deltaP `4.5139` edge `74.9979` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.4169` n `39` status `ready` deltaP `2.0638` edge `62.5282` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.8833` n `48` status `ready` deltaP `9.7561` edge `32.0919` maxDD `0.0`
- `market_context_high->unknown_1h` score `159.5652` n `48` status `ready` deltaP `3.2186` edge `13.2827` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.8557` n `39` status `ready` deltaP `-3.1784` edge `11.8522` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.8851` n `48` status `ready` deltaP `36.2847` edge `1.2312` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.1862` n `48` status `ready` deltaP `32.118` edge `1.3058` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.4356` n `48` status `ready` deltaP `22.2222` edge `0.8834` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.3407` n `39` status `ready` deltaP `38.555` edge `0.3257` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5801` n `48` status `ready` deltaP `31.3516` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.4599` n `48` status `ready` deltaP `34.2014` edge `0.1119` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4232` n `48` status `ready` deltaP `21.4939` edge `0.0809` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.4011` n `48` status `ready` deltaP `23.6111` edge `0.2047` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.0646` n `39` status `ready` deltaP `24.5388` edge `0.0426` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.8373` n `48` status `ready` deltaP `23.2639` edge `0.0352` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6259` n `48` status `ready` deltaP `15.2071` edge `0.0767` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.5372` n `48` status `ready` deltaP `8.1809` edge `0.16` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0365` n `39` status `ready` deltaP `17.2491` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7941` n `39` status `ready` deltaP `14.9469` edge `0.0353` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6797` n `48` status `ready` deltaP `15.6312` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
