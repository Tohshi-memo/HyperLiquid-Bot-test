# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T02:22:32.451291+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5391`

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

- `news_risk_high->unknown_4h` score `934.3037` n `39` status `ready` deltaP `7.704` edge `77.8145` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `539.6153` n `36` status `ready` deltaP `6.0659` edge `44.9275` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.213` n `37` status `ready` deltaP `6.2389` edge `21.412` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `241.8518` n `39` status `ready` deltaP `-1.6264` edge `20.1749` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.1096` n `39` status `ready` deltaP `9.6346` edge `4.212` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.2865` n `36` status `ready` deltaP `16.9362` edge `0.5603` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.0449` n `36` status `ready` deltaP `15.8771` edge `0.4227` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5522` n `36` status `ready` deltaP `22.1307` edge `0.107` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.4358` n `37` status `ready` deltaP `26.7236` edge `0.0459` maxDD `-0.6858`
- `market_context_high->commodity_24h` score `2.3345` n `36` status `ready` deltaP `20.2388` edge `0.0973` maxDD `-1.348`
- `market_context_high->index_24h` score `2.1334` n `36` status `ready` deltaP `24.4078` edge `0.0396` maxDD `-0.2963`
- `market_context_high->equity_24h` score `1.5974` n `36` status `ready` deltaP `19.9066` edge `0.0856` maxDD `-5.1486`
- `market_context_high->commodity_1h` score `1.3593` n `37` status `ready` deltaP `16.2203` edge `0.0269` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2062` n `39` status `ready` deltaP `18.5937` edge `0.0107` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8308` n `39` status `ready` deltaP `14.9625` edge `0.0041` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7956` n `37` status `ready` deltaP `5.9534` edge `0.0589` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.6403` n `39` status `ready` deltaP `19.3841` edge `-0.0209` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2343` n `39` status `ready` deltaP `8.0762` edge `0.0019` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1639` n `37` status `ready` deltaP `-10.4565` edge `0.1223` maxDD `-1.2215`
- `market_context_high->fx_24h` score `-0.1919` n `36` status `ready` deltaP `9.2865` edge `-0.0176` maxDD `-1.1797`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
