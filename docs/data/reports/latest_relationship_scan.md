# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T07:37:30.142548+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `7343`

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

- `news_risk_high->crypto_major_24h` score `88.5846` n `53` status `ready` deltaP `53.98` edge `7.2636` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.5174` n `53` status `ready` deltaP `56.8396` edge `5.878` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.8322` n `53` status `ready` deltaP `37.5688` edge `1.0861` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5508` n `53` status `ready` deltaP `32.8463` edge `1.0568` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9753` n `53` status `ready` deltaP `30.9797` edge `0.7877` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8572` n `33` status `ready` deltaP `17.828` edge `0.4373` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4532` n `33` status `ready` deltaP `18.6128` edge `0.3777` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5813` n `53` status `ready` deltaP `40.5431` edge `0.1257` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2947` n `53` status `ready` deltaP `40.0886` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5508` n `53` status `ready` deltaP `10.7954` edge `0.269` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.1498` n `53` status `ready` deltaP `21.9176` edge `0.0834` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.1279` n `53` status `ready` deltaP `29.7104` edge `-0.0165` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3505` n `53` status `ready` deltaP `20.9561` edge `0.0078` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2627` n `53` status `ready` deltaP `4.7763` edge `0.1697` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8224` n `53` status `ready` deltaP `12.7726` edge `0.0103` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5614` n `53` status `ready` deltaP `0.5436` edge `0.1019` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2858` n `53` status `ready` deltaP `6.7224` edge `0.0059` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.2038` n `33` status `ready` deltaP `13.0013` edge `-0.0169` maxDD `-1.1581`
- `market_context_high->fx_1h` score `-0.0115` n `33` status `ready` deltaP `5.4074` edge `0.0016` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
