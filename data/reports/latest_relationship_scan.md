# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T12:07:45.584528+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12588`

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

- `news_risk_high->unknown_24h` score `890.1769` n `34` status `ready` deltaP `5.0361` edge `74.165` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `19.9046` n `74` status `ready` deltaP `-3.8072` edge `1.7117` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.0338` n `34` status `ready` deltaP `45.9272` edge `0.1133` maxDD `0.0`
- `news_risk_high->metal_24h` score `2.1329` n `34` status `ready` deltaP `32.6027` edge `-0.021` maxDD `-0.1552`
- `news_risk_high->fx_24h` score `1.7915` n `34` status `ready` deltaP `23.1012` edge `0.0206` maxDD `-0.0254`
- `news_risk_high->fx_4h` score `0.7394` n `62` status `ready` deltaP `17.437` edge `0.0033` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.686` n `74` status `ready` deltaP `12.1622` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3369` n `62` status `ready` deltaP `13.2327` edge `-0.0018` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.3341` n `74` status `ready` deltaP `10.2201` edge `-0.0017` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.2076` n `139` status `ready` deltaP `5.5185` edge `0.0537` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3478` n `139` status `ready` deltaP `4.2606` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->index_1h` score `-0.3834` n `74` status `ready` deltaP `-3.0102` edge `-0.0017` maxDD `-0.1911`
- `news_risk_high->crypto_alt_1h` score `-0.4217` n `74` status `ready` deltaP `2.549` edge `0.0275` maxDD `-3.8849`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4515` n `139` status `ready` deltaP `2.0355` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5234` n `139` status `ready` deltaP `9.7681` edge `-0.0013` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6101` n `139` status `ready` deltaP `0.3597` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.8296` n `74` status `ready` deltaP `0.7566` edge `-0.0122` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8483` n `139` status `ready` deltaP `-1.4937` edge `0.0089` maxDD `-0.9491`
- `news_risk_high->commodity_4h` score `-0.8617` n `62` status `ready` deltaP `-4.2142` edge `0.0051` maxDD `-1.3322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
