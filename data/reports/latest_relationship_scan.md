# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T11:22:35.971011+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11768`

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

- `news_risk_high->unknown_24h` score `802.538` n `37` status `ready` deltaP `0.4544` edge `66.8923` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `20.5636` n `74` status `ready` deltaP `-1.4039` edge `1.7506` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9791` n `37` status `ready` deltaP `45.7539` edge `0.1099` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.3743` n `37` status `ready` deltaP `25.9684` edge `-0.0261` maxDD `-0.2664`
- `news_risk_high->fx_24h` score `1.3069` n `37` status `ready` deltaP `17.8978` edge `0.0192` maxDD `-0.0352`
- `news_risk_high->fx_4h` score `1.0959` n `62` status `ready` deltaP `21.8184` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7845` n `74` status `ready` deltaP `13.3638` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.3341` n `74` status `ready` deltaP `10.2201` edge `-0.0017` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.1013` n `62` status `ready` deltaP `8.8513` edge `-0.0028` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.1624` n `139` status `ready` deltaP `6.0384` edge `0.054` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3478` n `139` status `ready` deltaP `4.2606` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `news_risk_high->crypto_alt_1h` score `-0.4373` n `74` status `ready` deltaP `2.549` edge `0.0255` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.4437` n `139` status `ready` deltaP `2.1852` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5487` n `139` status `ready` deltaP `9.3108` edge `-0.0015` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.605` n `62` status `ready` deltaP `0.1672` edge `0.0075` maxDD `-1.2275`
- `market_context_high->fx_1h` score `-0.6221` n `139` status `ready` deltaP `0.21` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->index_1h` score `-0.6877` n `74` status `ready` deltaP `-4.2119` edge `-0.0017` maxDD `-0.2026`
- `news_risk_high->crypto_major_1h` score `-0.6923` n `74` status `ready` deltaP `1.9583` edge `-0.0026` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8245` n `139` status `ready` deltaP `-1.0364` edge `0.0089` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
