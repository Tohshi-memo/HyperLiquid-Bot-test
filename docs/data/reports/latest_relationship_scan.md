# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T20:22:29.365476+00:00`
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

- `market_context_high->unknown_24h` score `900.604` n `48` status `ready` deltaP `4.3403` edge `75.0214` maxDD `0.0`
- `news_risk_high->unknown_4h` score `753.3955` n `39` status `ready` deltaP `2.2162` edge `62.7754` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `388.8619` n `48` status `ready` deltaP `9.9085` edge `32.3391` maxDD `0.0`
- `market_context_high->unknown_1h` score `158.5885` n `48` status `ready` deltaP `3.0689` edge `13.2023` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `142.1238` n `39` status `ready` deltaP `-3.352` edge `11.8757` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.0184` n `48` status `ready` deltaP `34.375` edge `1.1717` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.4722` n `48` status `ready` deltaP `30.2083` edge `1.227` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.9445` n `48` status `ready` deltaP `20.8333` edge `0.8297` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1813` n `39` status `ready` deltaP `36.6453` edge `0.318` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6057` n `48` status `ready` deltaP `31.6565` edge `0.0274` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.3115` n `48` status `ready` deltaP `32.2917` edge `0.1056` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2997` n `48` status `ready` deltaP `23.6111` edge `0.1917` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.2992` n `48` status `ready` deltaP `20.2744` edge `0.0787` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.9406` n `39` status `ready` deltaP `23.3193` edge `0.0404` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.6245` n `48` status `ready` deltaP `21.3542` edge `0.0302` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4436` n `48` status `ready` deltaP `14.4586` edge `0.0665` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.2556` n `48` status `ready` deltaP `7.5711` edge `0.1406` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0621` n `39` status `ready` deltaP `17.554` edge `0.0061` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8052` n `39` status `ready` deltaP `15.2518` edge `0.0347` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
