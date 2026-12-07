# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T02:37:25.086643+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5897`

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

- `news_risk_high->crypto_major_24h` score `91.131` n `46` status `ready` deltaP `51.9701` edge `7.4892` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7193` n `46` status `ready` deltaP `55.9783` edge `5.9839` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.179` n `46` status `ready` deltaP `37.3189` edge `1.2` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3655` n `53` status `ready` deltaP `35.5902` edge `1.1064` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4453` n `53` status `ready` deltaP `32.5041` edge `0.8167` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.5206` n `46` status `ready` deltaP `39.3946` edge `0.1283` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3627` n `53` status `ready` deltaP `39.3264` edge `0.0423` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2593` n `53` status `ready` deltaP `39.6313` edge `0.0257` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.7647` n `46` status `ready` deltaP `32.3747` edge `0.0188` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.7595` n `53` status `ready` deltaP `11.5439` edge `0.2814` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.9747` n `46` status `ready` deltaP `20.5088` edge `0.0782` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3958` n `53` status `ready` deltaP `5.2254` edge `0.1778` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3433` n `53` status `ready` deltaP `20.9561` edge `0.0072` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8224` n `53` status `ready` deltaP `12.7726` edge `0.0103` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3266` n `53` status `ready` deltaP `7.1715` edge `0.0063` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `0.1359` n `53` status `ready` deltaP `-0.9808` edge `0.0766` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.1593` n `53` status `ready` deltaP `2.4715` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6476` n `53` status `ready` deltaP `-1.9009` edge `0.0164` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.784` n `53` status `ready` deltaP `-7.4116` edge `-0.0048` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0175` n `46` status `ready` deltaP `-6.1745` edge `0.0147` maxDD `-0.9858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
