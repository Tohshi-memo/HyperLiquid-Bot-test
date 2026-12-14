# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T16:52:47.111523+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `903.3505` n `48` status `ready` deltaP `3.6458` edge `75.2549` maxDD `0.0`
- `news_risk_high->unknown_4h` score `759.0188` n `39` status `ready` deltaP `1.3016` edge `63.2501` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `394.4851` n `48` status `ready` deltaP `8.9939` edge `32.8138` maxDD `0.0`
- `news_risk_high->unknown_24h` score `226.1994` n `37` status `ready` deltaP `-4.4623` edge `18.8894` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `167.3869` n `48` status `ready` deltaP `2.9192` edge `13.9365` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.1099` n `48` status `ready` deltaP `31.9444` edge `1.1122` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.2733` n `48` status `ready` deltaP `27.7777` edge `1.0895` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `6.9434` n `37` status `ready` deltaP `40.4561` edge `0.3254` maxDD `-0.3194`
- `market_context_high->crypto_major_24h` score `6.7078` n `48` status `ready` deltaP `19.7916` edge `0.8063` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.4816` n `48` status `ready` deltaP `30.2845` edge `0.0262` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1414` n `48` status `ready` deltaP `29.8611` edge `0.1` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1249` n `48` status `ready` deltaP `23.2639` edge `0.1716` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9917` n `48` status `ready` deltaP `18.1402` edge `0.0673` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.6331` n `39` status `ready` deltaP `21.1851` edge `0.029` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.3569` n `48` status `ready` deltaP `18.9236` edge `0.0241` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.2649` n `48` status `ready` deltaP `13.5604` edge `0.0576` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.9379` n `39` status `ready` deltaP `16.182` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8815` n `39` status `ready` deltaP `16.014` edge `0.0394` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.7726` n `48` status `ready` deltaP `6.1992` edge `0.1095` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6789` n `48` status `ready` deltaP `15.6312` edge `0.0046` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
