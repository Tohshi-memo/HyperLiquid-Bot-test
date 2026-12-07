# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T03:52:28.239216+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6266`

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

- `news_risk_high->crypto_major_24h` score `90.1991` n `51` status `ready` deltaP `53.462` edge `7.4016` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.4513` n `51` status `ready` deltaP `56.6176` edge `5.9573` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.0635` n `51` status `ready` deltaP `37.7451` edge `1.1042` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2197` n `53` status `ready` deltaP `35.1329` edge `1.0973` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3393` n `53` status `ready` deltaP `32.1992` edge `0.8099` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.56` n `51` status `ready` deltaP `40.2472` edge `0.1259` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3143` n `53` status `ready` deltaP `39.0216` edge `0.0403` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7546` n `53` status `ready` deltaP `11.6936` edge `0.28` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.4915` n `51` status `ready` deltaP `31.7198` edge `0.0004` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.3295` n `51` status `ready` deltaP `23.2639` edge `0.0894` maxDD `-0.6961`
- `news_risk_high->metal_4h` score `1.3651` n `53` status `ready` deltaP `21.1085` edge `0.008` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3586` n `53` status `ready` deltaP `5.0757` edge `0.1757` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8236` n `53` status `ready` deltaP `12.7726` edge `0.0104` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.3637` n `53` status `ready` deltaP `-0.2186` edge `0.0905` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.287` n `53` status `ready` deltaP `6.7224` edge `0.006` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1605` n `53` status `ready` deltaP `2.4715` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5697` n `53` status `ready` deltaP `-1.4518` edge `0.0199` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7739` n `53` status `ready` deltaP `-7.2619` edge `-0.0045` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.4793` n `51` status `ready` deltaP `-10.4371` edge `0.0087` maxDD `-1.3014`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
