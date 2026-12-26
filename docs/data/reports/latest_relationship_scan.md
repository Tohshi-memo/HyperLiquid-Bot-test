# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T08:22:30.903095+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11859`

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

- `news_risk_high->unknown_24h` score `909.6067` n `32` status `ready` deltaP `-1.0615` edge `75.8248` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `19.1201` n `62` status `ready` deltaP `0.9369` edge `1.6147` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.0259` n `32` status `ready` deltaP `45.7539` edge `0.1138` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.2285` n `32` status `ready` deltaP `29.0728` edge `0.0215` maxDD `-0.0352`
- `news_risk_high->metal_24h` score `1.3114` n `32` status `ready` deltaP `25.0921` edge `-0.0255` maxDD `-0.2664`
- `news_risk_high->fx_4h` score `1.2412` n `58` status `ready` deltaP `23.6052` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.1539` n `62` status `ready` deltaP `17.8916` edge `0.0027` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2504` n `62` status `ready` deltaP `8.7454` edge `-0.0026` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.0232` n `139` status `ready` deltaP `8.1182` edge `0.0556` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `0.0115` n `62` status `ready` deltaP `5.5872` edge `0.0391` maxDD `-2.6981`
- `news_risk_high->metal_4h` score `0.0087` n `58` status `ready` deltaP `7.1747` edge `-0.0035` maxDD `-0.4576`
- `market_context_high->metal_1h` score `-0.3089` n `139` status `ready` deltaP `5.0091` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3488` n `58` status `ready` deltaP `10.8277` edge `0.0584` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.3806` n `139` status `ready` deltaP `3.3828` edge `0.001` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5981` n `139` status `ready` deltaP `0.5094` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5983` n `139` status `ready` deltaP `8.4611` edge `-0.0022` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.7279` n `58` status `ready` deltaP `2.2096` edge `0.0091` maxDD `-1.0925`
- `news_risk_high->crypto_major_1h` score `-0.7742` n `62` status `ready` deltaP `1.7288` edge `-0.0136` maxDD `-5.1079`
- `market_context_high->index_4h` score `-0.7795` n `139` status `ready` deltaP `-0.2004` edge `0.0091` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
