# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T06:22:25.348315+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6196`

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

- `news_risk_high->crypto_major_24h` score `89.1066` n `53` status `ready` deltaP `53.98` edge `7.3071` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.8678` n `53` status `ready` deltaP `56.8396` edge `5.9072` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.7487` n `53` status `ready` deltaP `37.3952` edge `1.0803` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.7666` n `53` status `ready` deltaP `33.6085` edge `1.0697` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0703` n `53` status `ready` deltaP `31.1321` edge `0.7946` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9927` n `33` status `ready` deltaP `18.5765` edge `0.4436` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5491` n `33` status `ready` deltaP `19.2116` edge `0.3817` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5813` n `53` status `ready` deltaP `40.5431` edge `0.1257` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2959` n `53` status `ready` deltaP `40.0886` edge `0.0257` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1651` n `53` status `ready` deltaP `37.802` edge `0.036` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6863` n `53` status `ready` deltaP `11.5439` edge `0.2753` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.254` n `53` status `ready` deltaP `22.7856` edge `0.0863` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.2322` n `53` status `ready` deltaP `30.5785` edge `-0.0136` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3675` n `53` status `ready` deltaP `21.1085` edge `0.0082` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3586` n `53` status `ready` deltaP `5.3751` edge `0.1737` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8248` n `53` status `ready` deltaP `12.7726` edge `0.0105` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5434` n `53` status `ready` deltaP `0.5436` edge `0.1004` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.3242` n `53` status `ready` deltaP `7.1715` edge `0.0061` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.2054` n `33` status `ready` deltaP `13.0013` edge `-0.0167` maxDD `-1.1581`
- `market_context_high->fx_1h` score `0.0135` n `33` status `ready` deltaP `5.8565` edge `0.0018` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
