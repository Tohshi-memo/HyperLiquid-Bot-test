# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T03:22:42.355251+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6195`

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

- `news_risk_high->crypto_major_24h` score `91.5292` n `53` status `ready` deltaP `60.6227` edge `7.4647` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.9989` n `53` status `ready` deltaP `57.5978` edge `5.9964` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.6932` n `53` status `ready` deltaP `47.0259` edge `1.5948` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2483` n `53` status `ready` deltaP `36.2` edge `1.1759` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.0328` n `53` status `ready` deltaP `33.1138` edge `0.8616` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0113` n `53` status `ready` deltaP `50.8583` edge `0.1761` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.9626` n `53` status `ready` deltaP `30.6628` edge `0.2595` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.796` n `53` status `ready` deltaP `42.2228` edge `0.0591` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1085` n `53` status `ready` deltaP `12.7415` edge `0.3025` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `3.09` n `53` status `ready` deltaP `35.7215` edge `0.0236` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.6356` n `53` status `ready` deltaP `6.2733` edge `0.1908` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1723` n `53` status `ready` deltaP `16.3654` edge `0.0155` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.145` n `53` status `ready` deltaP `18.8219` edge `0.0049` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.7013` n `53` status `ready` deltaP `3.8973` edge `0.0912` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.178` n `53` status `ready` deltaP `5.5248` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3066` n `53` status `ready` deltaP `0.9745` edge `-0.0008` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.535` n `53` status `ready` deltaP `-0.7033` edge `0.0178` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6579` n `53` status `ready` deltaP `-5.3158` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0193` n `53` status `ready` deltaP `-1.6056` edge `0.0192` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
