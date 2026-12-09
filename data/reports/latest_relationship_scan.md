# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T17:52:30.537761+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9480`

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

- `news_risk_high->crypto_major_24h` score `87.228` n `50` status `ready` deltaP `52.9375` edge `7.0747` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `72.2974` n `50` status `ready` deltaP `45.7431` edge `5.7488` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9483` n `31` status `ready` deltaP `53.0488` edge `1.5587` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9929` n `50` status `ready` deltaP `46.2569` edge `1.3749` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3697` n `50` status `ready` deltaP `31.0488` edge `1.0495` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.2617` n `50` status `ready` deltaP `30.9146` edge `0.812` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.6845` n `31` status `ready` deltaP `31.5598` edge `0.7307` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1947` n `50` status `ready` deltaP `39.8819` edge `0.3826` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0984` n `50` status `ready` deltaP `51.7222` edge `0.1776` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9627` n `50` status `ready` deltaP `51.125` edge `0.1603` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2111` n `31` status `ready` deltaP `18.1089` edge `0.3422` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1382` n `50` status `ready` deltaP `44.6707` edge `0.0713` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7538` n `50` status `ready` deltaP `11.5928` edge `0.2806` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3196` n `50` status `ready` deltaP `29.5793` edge `0.0144` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8127` n `31` status `ready` deltaP `22.9987` edge `0.0289` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7459` n `50` status `ready` deltaP `7.7425` edge `0.1902` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6089` n `31` status `ready` deltaP `20.0285` edge `0.0188` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.5245` n `31` status `ready` deltaP `15.8881` edge `0.0735` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.4992` n `50` status `ready` deltaP `21.8841` edge `0.014` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.3393` n `50` status `ready` deltaP `7.372` edge `0.1212` maxDD `-1.3657`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
