# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T06:37:31.576850+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6065`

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

- `news_risk_high->unknown_4h` score `953.5466` n `39` status `ready` deltaP `5.5699` edge `79.4323` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `581.8422` n `31` status `ready` deltaP `3.4722` edge `48.4637` maxDD `0.0`
- `news_risk_high->unknown_24h` score `532.8831` n `39` status `ready` deltaP `-4.2201` edge `44.4448` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `229.0828` n `36` status `ready` deltaP `4.1417` edge `19.0818` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `14.5458` n `39` status `ready` deltaP `7.9879` edge `1.176` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5571` n `31` status `ready` deltaP `19.5788` edge `0.7319` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.8221` n `31` status `ready` deltaP `16.1066` edge `0.5394` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.2914` n `31` status `ready` deltaP `35.6351` edge `0.2132` maxDD `-0.1186`
- `market_context_high->crypto_alt_1h` score `2.8475` n `36` status `ready` deltaP `29.1251` edge `0.0642` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.8361` n `31` status `ready` deltaP `22.8327` edge `0.1259` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.6118` n `31` status `ready` deltaP `18.246` edge `0.1812` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3776` n `31` status `ready` deltaP `27.5202` edge `0.0392` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4791` n `36` status `ready` deltaP `11.416` edge `0.0793` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4238` n `36` status `ready` deltaP `16.3673` edge `0.0313` maxDD `-0.4077`
- `news_risk_high->fx_4h` score `1.1181` n `39` status `ready` deltaP `18.1637` edge `0.0067` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0897` n `39` status `ready` deltaP `22.2356` edge `0.0177` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.051` n `39` status `ready` deltaP `17.3742` edge `0.0059` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.2249` n `39` status `ready` deltaP `8.2259` edge `-0.0003` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.122` n `36` status `ready` deltaP `-9.519` edge `0.1527` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.107` n `39` status `ready` deltaP `6.7152` edge `0.0021` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
