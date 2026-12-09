# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T16:37:32.426366+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9360`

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

- `news_risk_high->crypto_major_24h` score `88.2935` n `50` status `ready` deltaP `53.8056` edge `7.1577` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `72.7461` n `50` status `ready` deltaP `46.6111` edge `5.7804` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.0001` n `31` status `ready` deltaP `53.2012` edge `1.562` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.8705` n `50` status `ready` deltaP `46.2569` edge `1.3647` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4215` n `50` status `ready` deltaP `31.2012` edge `1.0528` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.3137` n `50` status `ready` deltaP `31.2195` edge `0.8143` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7365` n `31` status `ready` deltaP `31.8647` edge `0.733` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1851` n `50` status `ready` deltaP `39.8819` edge `0.3818` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0864` n `50` status `ready` deltaP `51.7222` edge `0.1766` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9279` n `50` status `ready` deltaP `51.125` edge `0.1574` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1439` n `31` status `ready` deltaP `17.8095` edge `0.3386` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.092` n `50` status `ready` deltaP `44.2134` edge `0.0705` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6866` n `50` status `ready` deltaP `11.2934` edge `0.277` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3184` n `50` status `ready` deltaP `29.5793` edge `0.0143` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8115` n `31` status `ready` deltaP `22.9987` edge `0.0288` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.6944` n `50` status `ready` deltaP `7.5928` edge `0.1869` maxDD `-6.039`
- `market_context_high->equity_4h` score `1.6521` n `31` status `ready` deltaP `16.1929` edge `0.0821` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.6515` n `31` status `ready` deltaP `20.4858` edge `0.0193` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.4822` n `50` status `ready` deltaP `21.7317` edge `0.0136` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.4669` n `50` status `ready` deltaP `7.6768` edge `0.1298` maxDD `-1.3657`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
