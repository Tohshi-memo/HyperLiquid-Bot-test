# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T05:22:26.425425+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.6348` n `53` status `ready` deltaP `60.6227` edge `7.4735` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.6024` n `53` status `ready` deltaP `56.2114` edge `5.9726` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.2875` n `53` status `ready` deltaP `46.6793` edge `1.5633` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1155` n `53` status `ready` deltaP `35.5902` edge `1.1689` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7927` n `53` status `ready` deltaP `32.0467` edge `0.8487` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.089` n `53` status `ready` deltaP `51.7249` edge `0.1768` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.4383` n `53` status `ready` deltaP `32.0493` edge `0.2899` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.8104` n `53` status `ready` deltaP `42.2228` edge `0.0603` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.09` n `53` status `ready` deltaP `35.7215` edge `0.0236` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0746` n `53` status `ready` deltaP `37.802` edge `0.0225` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9742` n `53` status `ready` deltaP `11.8433` edge `0.2973` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4966` n `53` status `ready` deltaP `5.2254` edge `0.1862` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.2106` n `53` status `ready` deltaP `16.8145` edge `0.0157` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1704` n `53` status `ready` deltaP `18.9744` edge `0.006` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.2978` n `53` status `ready` deltaP `2.6778` edge `0.0657` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1517` n `53` status `ready` deltaP `5.2254` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2731` n `53` status `ready` deltaP `1.2739` edge `0.0` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6836` n `53` status `ready` deltaP `-1.7512` edge `0.0124` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6937` n `53` status `ready` deltaP `-5.9146` edge `-0.0032` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.024` n `53` status `ready` deltaP `-1.6056` edge `0.0186` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
