# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T08:07:33.321361+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11765`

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

- `news_risk_high->unknown_24h` score `942.7173` n `31` status `ready` deltaP `-1.4647` edge `78.5867` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `21.6129` n `61` status `ready` deltaP `0.8222` edge `1.8232` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.0295` n `31` status `ready` deltaP `45.7539` edge `0.1141` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.4281` n `31` status `ready` deltaP `31.4922` edge `0.022` maxDD `-0.0352`
- `news_risk_high->metal_24h` score `1.2676` n `31` status `ready` deltaP `24.5598` edge `-0.0256` maxDD `-0.2664`
- `news_risk_high->fx_4h` score `1.2424` n `58` status `ready` deltaP `23.6052` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.1224` n `61` status `ready` deltaP `17.5125` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2167` n `61` status `ready` deltaP `8.1108` edge `-0.0027` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2049` n `61` status `ready` deltaP `6.3365` edge `0.043` maxDD `-2.4536`
- `market_context_high->metal_24h` score `0.0382` n `139` status `ready` deltaP `8.2915` edge `0.0557` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `0.0087` n `58` status `ready` deltaP `7.1747` edge `-0.0035` maxDD `-0.4576`
- `market_context_high->metal_1h` score `-0.3089` n `139` status `ready` deltaP `5.0091` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3496` n `58` status `ready` deltaP `10.8277` edge `0.0583` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.3884` n `139` status `ready` deltaP `3.2331` edge `0.001` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5862` n `139` status `ready` deltaP `0.6591` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5983` n `139` status `ready` deltaP `8.4611` edge `-0.0022` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.7279` n `58` status `ready` deltaP `2.2096` edge `0.0091` maxDD `-1.0925`
- `market_context_high->index_4h` score `-0.7795` n `139` status `ready` deltaP `-0.2004` edge `0.0091` maxDD `-0.9491`
- `news_risk_high->crypto_major_1h` score `-0.8297` n `61` status `ready` deltaP `0.962` edge `-0.0156` maxDD `-5.1079`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
