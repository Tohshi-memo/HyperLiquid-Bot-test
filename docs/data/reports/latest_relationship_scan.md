# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T08:07:27.223590+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `7339`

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

- `news_risk_high->crypto_major_24h` score `88.4274` n `53` status `ready` deltaP `53.98` edge `7.2505` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.407` n `53` status `ready` deltaP `56.8396` edge `5.8688` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.0269` n `31` status `ready` deltaP `51.9571` edge `1.8276` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.0498` n `31` status `ready` deltaP `49.5427` edge `1.5072` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.8893` n `53` status `ready` deltaP `37.7424` edge `1.0897` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4568` n `53` status `ready` deltaP `32.5414` edge `1.051` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9077` n `53` status `ready` deltaP `30.6748` edge `0.7841` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8548` n `33` status `ready` deltaP `17.828` edge `0.4371` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4544` n `33` status `ready` deltaP `18.6128` edge `0.3778` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5825` n `53` status `ready` deltaP `40.5431` edge `0.1258` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.662` n `31` status `ready` deltaP `18.6811` edge `0.233` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2947` n `53` status `ready` deltaP `40.0886` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5484` n `53` status `ready` deltaP `10.7954` edge `0.2688` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.11` n `53` status `ready` deltaP `21.5703` edge `0.0824` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.0894` n `53` status `ready` deltaP `29.3632` edge `-0.0174` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3177` n `53` status `ready` deltaP `20.6512` edge `0.0071` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2639` n `53` status `ready` deltaP `4.7763` edge `0.1698` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.0735` n `31` status `ready` deltaP `16.4732` edge `0.0108` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8368` n `53` status `ready` deltaP `12.9223` edge `0.0105` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
