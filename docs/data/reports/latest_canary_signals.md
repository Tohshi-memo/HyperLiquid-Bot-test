# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T10:37:48.176008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.6903` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.5219` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1553` n `13`; crypto_alt avg `-0.0075` n `240`; crypto_major avg `-0.0129` n `8`; equity avg `-0.0215` n `170`; fx avg `-0.0034` n `6`; index avg `0.0001` n `27`; metal avg `0.0072` n `21`; unknown avg `0.0557` n `1289`
- 1h: commodity avg `0.1203` n `13`; crypto_alt avg `-0.1746` n `240`; crypto_major avg `-0.2814` n `8`; equity avg `-0.0856` n `170`; fx avg `0.0244` n `6`; index avg `0.0031` n `27`; metal avg `0.0222` n `21`; unknown avg `-0.0288` n `1265`
- 4h: commodity avg `0.0126` n `13`; crypto_alt avg `-1.3161` n `240`; crypto_major avg `-1.498` n `8`; equity avg `0.1923` n `170`; fx avg `0.0127` n `6`; index avg `0.0239` n `27`; metal avg `-0.0929` n `21`; unknown avg `0.1006` n `1045`
- 24h: commodity avg `-0.0383` n `13`; crypto_alt avg `-2.8947` n `240`; crypto_major avg `-2.3691` n `8`; equity avg `1.4368` n `170`; fx avg `-0.1033` n `6`; index avg `0.1206` n `27`; metal avg `-0.0223` n `21`; unknown avg `1.0999` n `883`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
