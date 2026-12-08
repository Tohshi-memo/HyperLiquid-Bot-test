# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T04:22:26.529375+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.5364` n `53` status `ready` deltaP `60.6227` edge `7.4653` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.7562` n `53` status `ready` deltaP `56.9046` edge `5.9808` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.4807` n `53` status `ready` deltaP `46.6793` edge `1.5794` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2169` n `53` status `ready` deltaP `36.0475` edge `1.1743` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.9157` n `53` status `ready` deltaP `32.5041` edge `0.8559` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0727` n `53` status `ready` deltaP `51.5516` edge `0.1766` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.1993` n `53` status `ready` deltaP `31.356` edge `0.2746` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.8032` n `53` status `ready` deltaP `42.2228` edge `0.0597` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0828` n `53` status `ready` deltaP `35.7215` edge `0.023` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `3.0413` n `53` status `ready` deltaP `12.2924` edge `0.2999` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5697` n `53` status `ready` deltaP `5.8242` edge `0.1883` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1723` n `53` status `ready` deltaP `16.3654` edge `0.0155` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.151` n `53` status `ready` deltaP `18.8219` edge `0.0054` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.4809` n `53` status `ready` deltaP `3.2875` edge `0.0769` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1649` n `53` status `ready` deltaP `5.3751` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2874` n `53` status `ready` deltaP `1.1242` edge `-0.0002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5997` n `53` status `ready` deltaP `-1.1524` edge `0.0154` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6672` n `53` status `ready` deltaP `-5.4655` edge `-0.0028` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0201` n `53` status `ready` deltaP `-1.6056` edge `0.0191` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
