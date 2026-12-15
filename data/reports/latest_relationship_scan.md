# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T11:37:25.527836+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `748.3861` n `39` status `ready` deltaP `2.6736` edge `62.3549` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `722.7275` n `48` status `ready` deltaP `4.5139` edge `60.1972` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.8525` n `48` status `ready` deltaP `10.3659` edge `31.9186` maxDD `0.0`
- `market_context_high->unknown_1h` score `163.6933` n `48` status `ready` deltaP `3.0689` edge `13.6277` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.5925` n `48` status `ready` deltaP `38.5417` edge `1.5251` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.4973` n `48` status `ready` deltaP `34.2014` edge `1.3318` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.5393` n `48` status `ready` deltaP `27.4305` edge `1.2466` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9788` n `39` status `ready` deltaP `44.6314` edge `0.367` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.8756` n `48` status `ready` deltaP `12.2967` edge `0.2441` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.7037` n `48` status `ready` deltaP `36.8056` edge `0.1258` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4026` n `48` status `ready` deltaP `29.5223` edge `0.0247` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.3662` n `48` status `ready` deltaP `21.875` edge `0.2118` maxDD `-1.6753`
- `market_context_high->fx_24h` score `2.0216` n `48` status `ready` deltaP `24.6528` edge `0.0413` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9661` n `48` status `ready` deltaP `17.8354` edge `0.0672` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.9112` n `48` status `ready` deltaP `16.7041` edge `0.0905` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6075` n `39` status `ready` deltaP `20.8803` edge `0.0289` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.29` n `48` status `ready` deltaP `3.4045` edge `0.4082` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0888` n `39` status `ready` deltaP `18.6054` edge `0.0487` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8589` n `39` status `ready` deltaP `15.4198` edge `0.0034` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.6879` n `48` status `ready` deltaP `3.9634` edge `0.1388` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
