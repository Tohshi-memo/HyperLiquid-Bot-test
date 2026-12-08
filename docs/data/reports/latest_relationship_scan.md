# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T03:07:39.380688+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.5172` n `53` status `ready` deltaP `60.6227` edge `7.4637` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.0499` n `53` status `ready` deltaP `57.7711` edge `5.9995` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.7551` n `53` status `ready` deltaP `47.1992` edge `1.5988` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2387` n `53` status `ready` deltaP `36.2` edge `1.1751` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.046` n `53` status `ready` deltaP `33.1138` edge `0.8627` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0089` n `53` status `ready` deltaP `50.8583` edge `0.1759` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.9007` n `53` status `ready` deltaP `30.4895` edge `0.2555` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.779` n `53` status `ready` deltaP `42.0703` edge `0.0587` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1049` n `53` status `ready` deltaP `12.7415` edge `0.3022` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `3.0912` n `53` status `ready` deltaP `35.7215` edge `0.0237` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.6356` n `53` status `ready` deltaP `6.2733` edge `0.1908` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1699` n `53` status `ready` deltaP `16.3654` edge `0.0153` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1402` n `53` status `ready` deltaP `18.8219` edge `0.0045` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.7591` n `53` status `ready` deltaP `4.0497` edge `0.095` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1792` n `53` status `ready` deltaP `5.5248` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.321` n `53` status `ready` deltaP `0.8248` edge `-0.001` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5038` n `53` status `ready` deltaP `-0.5536` edge `0.0194` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6493` n `53` status `ready` deltaP `-5.1661` edge `-0.0025` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0193` n `53` status `ready` deltaP `-1.6056` edge `0.0192` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
