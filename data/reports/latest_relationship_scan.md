# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T04:07:31.004147+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6346`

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

- `news_risk_high->crypto_major_24h` score `89.9982` n `52` status `ready` deltaP `53.726` edge `7.3831` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.4051` n `52` status `ready` deltaP `56.7308` edge `5.9527` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.8068` n `52` status `ready` deltaP `37.8205` edge `1.0823` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.1907` n `53` status `ready` deltaP `34.9805` edge `1.0959` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3333` n `53` status `ready` deltaP `32.1992` edge `0.8094` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.5612` n `52` status `ready` deltaP `40.398` edge `0.125` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2961` n `53` status `ready` deltaP `38.8691` edge `0.0398` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2436` n `53` status `ready` deltaP `39.4789` edge `0.0254` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7774` n `53` status `ready` deltaP `11.8433` edge `0.2809` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.4362` n `52` status `ready` deltaP `31.5838` edge `-0.0033` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.3909` n `52` status `ready` deltaP `23.7313` edge `0.0914` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3814` n `53` status `ready` deltaP `5.2254` edge `0.1766` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3699` n `53` status `ready` deltaP `21.1085` edge `0.0084` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8248` n `53` status `ready` deltaP `12.7726` edge `0.0105` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.4035` n `53` status `ready` deltaP `-0.0661` edge `0.0928` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.287` n `53` status `ready` deltaP `6.7224` edge `0.006` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1473` n `53` status `ready` deltaP `2.6212` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5445` n `53` status `ready` deltaP `-1.3021` edge `0.021` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7653` n `53` status `ready` deltaP `-7.1122` edge `-0.0044` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5691` n `52` status `ready` deltaP `-11.1913` edge `0.0074` maxDD `-1.3829`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
