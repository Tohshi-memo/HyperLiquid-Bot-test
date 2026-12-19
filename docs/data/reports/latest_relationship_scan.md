# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T13:07:39.911146+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4500`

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

- `news_risk_high->unknown_4h` score `962.1756` n `39` status `ready` deltaP `7.2467` edge `80.1402` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `562.2449` n `35` status `ready` deltaP `6.0659` edge `46.8133` maxDD `0.0`
- `market_context_high->unknown_1h` score `264.3074` n `37` status `ready` deltaP `6.0892` edge `22.0042` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.8006` n `39` status `ready` deltaP `-1.6264` edge `17.8373` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `35.5769` n `46` status `ready` deltaP `9.2619` edge `2.9201` maxDD `-0.7014`
- `market_context_high->unknown_4h` score `18.635` n `36` status `ready` deltaP `-1.7277` edge `1.6139` maxDD `-1.9569`
- `market_context_high->crypto_alt_24h` score `4.1069` n `35` status `ready` deltaP `15.2761` edge `0.3064` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7033` n `35` status `ready` deltaP `23.2434` edge `0.108` maxDD `-1.348`
- `market_context_high->crypto_alt_1h` score `2.482` n `37` status `ready` deltaP `27.3305` edge `0.0457` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.3624` n `35` status `ready` deltaP `21.2577` edge `0.097` maxDD `-1.6814`
- `market_context_high->index_24h` score `1.8273` n `35` status `ready` deltaP `22.8918` edge `0.0242` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3665` n `37` status `ready` deltaP `16.2203` edge `0.0275` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.2744` n `36` status `ready` deltaP `10.3489` edge `0.0695` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `1.0612` n `39` status `ready` deltaP `16.9169` edge `0.0098` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8855` n `39` status `ready` deltaP `15.5723` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8803` n `39` status `ready` deltaP `23.0236` edge `-0.0144` maxDD `-0.4321`
- `market_context_high->crypto_major_24h` score `0.7333` n `35` status `ready` deltaP `14.766` edge `0.0708` maxDD `-6.9842`
- `news_risk_high->metal_1h` score `0.704` n `46` status `ready` deltaP `12.295` edge `0.0024` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.0043` n `35` status `ready` deltaP `12.7755` edge `-0.0157` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.0654` n `39` status `ready` deltaP `5.6481` edge `-0.0129` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
