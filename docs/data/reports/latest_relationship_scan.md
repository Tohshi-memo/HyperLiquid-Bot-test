# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T03:37:25.149976+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6260`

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

- `news_risk_high->crypto_major_24h` score `90.3764` n `50` status `ready` deltaP `53.1875` edge `7.4182` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.4958` n `50` status `ready` deltaP `56.5` edge `5.9618` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.3141` n `50` status `ready` deltaP `37.6667` edge `1.1256` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2559` n `53` status `ready` deltaP `35.2853` edge `1.0993` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3623` n `53` status `ready` deltaP `32.3516` edge `0.8108` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.557` n `50` status `ready` deltaP `40.0903` edge `0.1267` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3337` n `53` status `ready` deltaP `39.174` edge `0.0409` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7594` n `53` status `ready` deltaP `11.6936` edge `0.2804` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.5563` n `50` status `ready` deltaP `31.8542` edge `0.0049` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.2648` n `50` status `ready` deltaP `22.7708` edge `0.0873` maxDD `-0.6961`
- `news_risk_high->metal_4h` score `1.3603` n `53` status `ready` deltaP `21.1085` edge `0.0076` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3574` n `53` status `ready` deltaP `5.0757` edge `0.1756` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8236` n `53` status `ready` deltaP `12.7726` edge `0.0104` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.3179` n `53` status `ready` deltaP `-0.371` edge `0.0877` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.287` n `53` status `ready` deltaP `6.7224` edge `0.006` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1736` n `53` status `ready` deltaP `2.3218` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5865` n `53` status `ready` deltaP `-1.6015` edge `0.0195` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7739` n `53` status `ready` deltaP `-7.2619` edge `-0.0045` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3886` n `50` status `ready` deltaP `-9.6528` edge `0.01` maxDD `-1.227`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
