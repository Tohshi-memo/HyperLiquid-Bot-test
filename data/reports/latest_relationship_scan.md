# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T07:22:30.812263+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5285`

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

- `news_risk_high->unknown_4h` score `933.3754` n `39` status `ready` deltaP `7.0943` edge `77.7412` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `494.7161` n `36` status `ready` deltaP `6.0659` edge `41.1859` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.101` n `37` status `ready` deltaP `6.2389` edge `21.236` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `196.9526` n `39` status `ready` deltaP `-1.6264` edge `16.4333` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `48.9976` n `39` status `ready` deltaP `9.6346` edge `4.036` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.8707` n `36` status `ready` deltaP `16.0697` edge `0.4481` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.2281` n `36` status `ready` deltaP `15.8771` edge `0.2713` maxDD `-6.9842`
- `market_context_high->commodity_24h` score `2.6651` n `36` status `ready` deltaP `23.5317` edge `0.1029` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.527` n `36` status `ready` deltaP `22.1307` edge `0.1049` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.3304` n `37` status `ready` deltaP `25.8254` edge `0.0431` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.9314` n `36` status `ready` deltaP `23.368` edge `0.0297` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3473` n `37` status `ready` deltaP `16.0706` edge `0.0269` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.06` n `39` status `ready` deltaP `16.9169` edge `0.0097` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.8552` n `39` status `ready` deltaP `22.677` edge `-0.0153` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.8346` n `37` status `ready` deltaP `6.4107` edge `0.0591` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.7064` n `39` status `ready` deltaP `13.4381` edge `0.0039` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2429` n `39` status `ready` deltaP `8.2259` edge `0.002` maxDD `-0.056`
- `market_context_high->equity_24h` score `0.2018` n `36` status `ready` deltaP `19.9066` edge `-0.0307` maxDD `-5.1486`
- `market_context_high->fx_24h` score `-0.1445` n `36` status `ready` deltaP `10.1531` edge `-0.0173` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.2062` n `39` status `ready` deltaP `3.3615` edge `-0.0157` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
