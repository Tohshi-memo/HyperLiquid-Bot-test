# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T08:37:40.773472+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6642` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.025` n `13`; crypto_alt avg `0.2649` n `240`; crypto_major avg `0.5292` n `8`; equity avg `0.0961` n `169`; fx avg `0.0025` n `6`; index avg `0.0072` n `27`; metal avg `-0.0112` n `21`; unknown avg `0.3804` n `1176`
- 1h: commodity avg `0.0945` n `13`; crypto_alt avg `0.3672` n `240`; crypto_major avg `0.5929` n `8`; equity avg `0.0595` n `169`; fx avg `0.0029` n `6`; index avg `-0.0065` n `27`; metal avg `0.0966` n `21`; unknown avg `0.2733` n `1086`
- 4h: commodity avg `-0.0499` n `13`; crypto_alt avg `1.2836` n `240`; crypto_major avg `1.7715` n `8`; equity avg `0.3133` n `169`; fx avg `0.0001` n `6`; index avg `0.0381` n `27`; metal avg `0.1073` n `21`; unknown avg `0.4603` n `1062`
- 24h: commodity avg `0.1695` n `13`; crypto_alt avg `5.2773` n `240`; crypto_major avg `6.6496` n `8`; equity avg `0.1792` n `169`; fx avg `-0.087` n `6`; index avg `0.0692` n `27`; metal avg `0.1193` n `21`; unknown avg `1.0402` n `969`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
