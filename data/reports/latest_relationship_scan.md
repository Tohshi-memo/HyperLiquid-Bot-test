# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T20:07:27.603320+00:00`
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

- `market_context_high->unknown_24h` score `900.3645` n `48` status `ready` deltaP `4.1667` edge `75.0026` maxDD `0.0`
- `news_risk_high->unknown_4h` score `755.6395` n `39` status `ready` deltaP `2.2162` edge `62.9624` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `391.1059` n `48` status `ready` deltaP `9.9085` edge `32.5261` maxDD `0.0`
- `market_context_high->unknown_1h` score `158.5753` n `48` status `ready` deltaP `3.0689` edge `13.2012` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.8843` n `39` status `ready` deltaP `-3.5256` edge `11.8569` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.9433` n `48` status `ready` deltaP `34.2014` edge `1.1666` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.3727` n `48` status `ready` deltaP `30.0347` edge `1.2154` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.905` n `48` status `ready` deltaP `20.6597` edge `0.8258` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1676` n `39` status `ready` deltaP `36.4717` edge `0.3174` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6045` n `48` status `ready` deltaP `31.6565` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.2985` n `48` status `ready` deltaP `32.1181` edge `0.1051` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2896` n `48` status `ready` deltaP `23.6111` edge `0.1904` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.2822` n `48` status `ready` deltaP `20.122` edge `0.0783` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.9236` n `39` status `ready` deltaP `23.1669` edge `0.04` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.6046` n `48` status `ready` deltaP `21.1806` edge `0.0297` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4196` n `48` status `ready` deltaP `14.3089` edge `0.0655` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.234` n `48` status `ready` deltaP `7.5711` edge `0.1388` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8068` n `39` status `ready` deltaP `15.2518` edge `0.0349` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
