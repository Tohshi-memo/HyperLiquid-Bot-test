# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T19:52:29.108389+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `89.8652` n `53` status `ready` deltaP `56.9831` edge `7.3503` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7765` n `53` status `ready` deltaP `58.1178` edge `5.9744` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.0939` n `53` status `ready` deltaP `44.5996` edge `1.4777` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.892` n `53` status `ready` deltaP `32.7618` edge `1.0858` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1966` n `53` status `ready` deltaP `31.3604` edge `0.8036` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3392` n `53` status `ready` deltaP `45.8323` edge `0.1536` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3073` n `53` status `ready` deltaP `38.6348` edge `0.0423` maxDD `-0.2737`
- `news_risk_high->commodity_24h` score `3.1799` n `53` status `ready` deltaP `25.4635` edge `0.1456` maxDD `-0.6961`
- `news_risk_high->fx_4h` score `2.9733` n `53` status `ready` deltaP `36.6561` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.7171` n `53` status `ready` deltaP `33.2952` edge `0.0087` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.6593` n `53` status `ready` deltaP `11.4618` edge `0.2736` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.7933` n `53` status `ready` deltaP `3.9718` edge `0.1817` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3208` n `53` status `ready` deltaP `20.5853` edge `0.0078` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2744` n `53` status `ready` deltaP `4.8481` edge `0.1702` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.9873` n `53` status `ready` deltaP `14.488` edge `0.0126` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.161` n `53` status `ready` deltaP `5.2966` edge `0.005` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.2205` n `53` status `ready` deltaP `-0.4766` edge `0.0425` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2356` n `53` status `ready` deltaP `1.6527` edge `0.0006` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6539` n `53` status `ready` deltaP `-5.2402` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2581` n `53` status `ready` deltaP `-5.4184` edge `0.014` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
