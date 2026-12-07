# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T12:22:27.241304+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `87.6354` n `53` status `ready` deltaP `53.98` edge `7.1845` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.9942` n `53` status `ready` deltaP `56.8396` edge `5.8344` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7087` n `33` status `ready` deltaP `51.0856` edge `1.8069` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.7558` n `33` status `ready` deltaP `48.628` edge `1.4888` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.945` n `53` status `ready` deltaP `39.4785` edge `1.1661` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0678` n `53` status `ready` deltaP `31.4744` edge `1.0257` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6065` n `53` status `ready` deltaP `29.7601` edge `0.7651` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9423` n `33` status `ready` deltaP `18.2771` edge `0.4414` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5479` n `33` status `ready` deltaP `19.2116` edge `0.3816` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.6443` n `53` status `ready` deltaP `40.7167` edge `0.1298` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.7929` n `33` status `ready` deltaP `20.2883` edge `0.2332` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2329` n `53` status `ready` deltaP `38.2594` edge `0.0386` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0952` n `53` status `ready` deltaP `37.9545` edge `0.0232` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6359` n `53` status `ready` deltaP `11.2445` edge `0.2731` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.1375` n `53` status `ready` deltaP `29.7104` edge `-0.0157` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9612` n `53` status `ready` deltaP `20.3551` edge `0.0781` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3574` n `53` status `ready` deltaP `5.3751` edge `0.1736` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.142` n `53` status `ready` deltaP `19.2792` edge `0.0016` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.0592` n `33` status `ready` deltaP `16.6852` edge `0.0082` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8752` n `53` status `ready` deltaP `13.2217` edge `0.0117` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
