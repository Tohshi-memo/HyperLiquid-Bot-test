# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T04:37:29.997355+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6141`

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

- `news_risk_high->crypto_major_24h` score `91.5556` n `53` status `ready` deltaP `60.6227` edge `7.4669` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7159` n `53` status `ready` deltaP `56.7313` edge `5.9786` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.4375` n `53` status `ready` deltaP `46.6793` edge `1.5758` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1939` n `53` status `ready` deltaP `35.8951` edge `1.1734` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8879` n `53` status `ready` deltaP `32.3516` edge `0.8546` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0739` n `53` status `ready` deltaP `51.5516` edge `0.1767` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2587` n `53` status `ready` deltaP `31.5294` edge `0.2784` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.8056` n `53` status `ready` deltaP `42.2228` edge `0.0599` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0852` n `53` status `ready` deltaP `35.7215` edge `0.0232` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `3.0377` n `53` status `ready` deltaP `12.2924` edge `0.2996` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5541` n `53` status `ready` deltaP `5.6745` edge `0.188` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1842` n `53` status `ready` deltaP `16.5151` edge `0.0155` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1522` n `53` status `ready` deltaP `18.8219` edge `0.0055` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.4448` n `53` status `ready` deltaP `3.1351` edge `0.0749` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2743` n `53` status `ready` deltaP `1.2739` edge `-0.0001` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6153` n `53` status `ready` deltaP `-1.3021` edge `0.0151` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6672` n `53` status `ready` deltaP `-5.4655` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0209` n `53` status `ready` deltaP `-1.6056` edge `0.019` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
