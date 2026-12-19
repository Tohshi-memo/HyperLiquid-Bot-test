# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T03:22:33.898168+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5387`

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

- `news_risk_high->unknown_4h` score `934.1976` n `39` status `ready` deltaP `7.2467` edge `77.8087` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `531.0533` n `36` status `ready` deltaP `6.0659` edge `44.214` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.2166` n `37` status `ready` deltaP `6.2389` edge `21.4123` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `233.2898` n `39` status `ready` deltaP `-1.6264` edge `19.4614` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.1132` n `39` status `ready` deltaP `9.6346` edge `4.2123` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.0285` n `36` status `ready` deltaP `16.9362` edge `0.5388` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.6573` n `36` status `ready` deltaP `15.8771` edge `0.3904` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5637` n `36` status `ready` deltaP `22.304` edge `0.1068` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.4993` n `37` status `ready` deltaP `27.1727` edge `0.0482` maxDD `-0.6858`
- `market_context_high->commodity_24h` score `2.3821` n `36` status `ready` deltaP `20.7587` edge `0.0978` maxDD `-1.348`
- `market_context_high->index_24h` score `2.0515` n `36` status `ready` deltaP `23.7146` edge `0.0374` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3197` n `37` status `ready` deltaP `15.7712` edge `0.0266` maxDD `-0.4077`
- `market_context_high->equity_24h` score `1.3178` n `36` status `ready` deltaP `19.9066` edge `0.0623` maxDD `-5.1486`
- `news_risk_high->metal_4h` score `1.205` n `39` status `ready` deltaP `18.5937` edge `0.0106` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.832` n `39` status `ready` deltaP `14.9625` edge `0.0042` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7762` n `37` status `ready` deltaP `5.801` edge `0.0583` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.6713` n `39` status `ready` deltaP `19.904` edge `-0.0204` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2585` n `39` status `ready` deltaP `8.5253` edge `0.002` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1803` n `37` status `ready` deltaP `-10.4565` edge `0.1202` maxDD `-1.2215`
- `market_context_high->fx_24h` score `-0.1813` n `36` status `ready` deltaP `9.4598` edge `-0.0174` maxDD `-1.1797`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
