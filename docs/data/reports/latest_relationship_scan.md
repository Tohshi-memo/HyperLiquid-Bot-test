# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T21:52:33.546541+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5992`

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

- `news_risk_high->crypto_major_24h` score `90.7297` n `53` status `ready` deltaP `58.3696` edge `7.4131` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2235` n `53` status `ready` deltaP `58.2911` edge `6.0105` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.1552` n `53` status `ready` deltaP `45.986` edge `1.5569` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2577` n `53` status `ready` deltaP `33.5229` edge `1.1112` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3637` n `53` status `ready` deltaP `31.6648` edge `0.8155` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5437` n `53` status `ready` deltaP `47.2188` edge `0.1614` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.6448` n `53` status `ready` deltaP `26.85` edge `0.1751` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.4186` n `53` status `ready` deltaP `39.3958` edge `0.0465` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.949` n `53` status `ready` deltaP `36.3517` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.8953` n `53` status `ready` deltaP `34.6817` edge `0.0143` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.8278` n `53` status `ready` deltaP `12.1427` edge `0.2831` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.692` n `53` status `ready` deltaP `4.5806` edge `0.1692` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3718` n `53` status `ready` deltaP `5.2254` edge `0.1758` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1838` n `53` status `ready` deltaP `19.3676` edge `0.0045` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0632` n `53` status `ready` deltaP `15.3175` edge `0.0134` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1553` n `53` status `ready` deltaP `5.2254` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3006` n `53` status `ready` deltaP `0.9745` edge `-0.0003` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4019` n `53` status `ready` deltaP `-0.2542` edge `0.0259` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6594` n `53` status `ready` deltaP `-5.3158` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1673` n `53` status `ready` deltaP `-4.032` edge `0.0164` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
