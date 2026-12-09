# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T04:37:30.364564+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `92.0779` n `52` status `ready` deltaP `56.6907` edge `7.5179` maxDD `-15.8143`
- `news_risk_high->crypto_alt_24h` score `72.8019` n `52` status `ready` deltaP `44.2308` edge `5.8191` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.194` n `52` status `ready` deltaP `39.8905` edge `1.1841` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8021` n `52` status `ready` deltaP `35.0024` edge `1.1467` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6286` n `52` status `ready` deltaP `32.1412` edge `0.8344` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.436` n `52` status `ready` deltaP `39.8905` edge `0.4033` maxDD `-0.6322`
- `news_risk_high->index_24h` score `5.5135` n `52` status `ready` deltaP `46.3008` edge `0.165` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0062` n `52` status `ready` deltaP `45.9936` edge `0.1148` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2107` n `52` status `ready` deltaP `44.6764` edge `0.0773` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8511` n `52` status `ready` deltaP `11.0087` edge `0.2926` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7361` n `52` status `ready` deltaP `34.0056` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4839` n `52` status `ready` deltaP `5.2165` edge `0.1852` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.435` n `52` status `ready` deltaP `21.8926` edge `0.0086` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4012` n `52` status `ready` deltaP `18.4477` edge `0.0207` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.1772` n `52` status `ready` deltaP `5.6755` edge `0.119` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1875` n `52` status `ready` deltaP `5.6426` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1892` n `52` status `ready` deltaP `1.1746` edge `0.0341` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3775` n `52` status `ready` deltaP `0.1037` edge `-0.0009` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6071` n `52` status `ready` deltaP `-4.445` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6419` n `52` status `ready` deltaP `-10.3232` edge `-0.0025` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
