# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T21:07:33.742911+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.5276` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3517` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0256` n `13`; crypto_alt avg `-0.1995` n `240`; crypto_major avg `-0.53` n `8`; equity avg `0.1629` n `169`; fx avg `-0.0005` n `6`; index avg `0.0355` n `27`; metal avg `-0.0057` n `21`; unknown avg `5.5751` n `1231`
- 1h: commodity avg `-0.0078` n `13`; crypto_alt avg `1.1688` n `240`; crypto_major avg `1.4369` n `8`; equity avg `0.2421` n `169`; fx avg `-0.0073` n `6`; index avg `0.0359` n `27`; metal avg `-0.0907` n `21`; unknown avg `260.2585` n `1231`
- 4h: commodity avg `-0.2421` n `13`; crypto_alt avg `-0.9171` n `240`; crypto_major avg `-1.3617` n `8`; equity avg `-0.5408` n `169`; fx avg `-0.0221` n `6`; index avg `-0.01` n `27`; metal avg `-0.0196` n `21`; unknown avg `10.6168` n `1207`
- 24h: commodity avg `-0.4292` n `13`; crypto_alt avg `-3.6648` n `240`; crypto_major avg `-6.1648` n `8`; equity avg `2.5331` n `169`; fx avg `-0.1806` n `6`; index avg `0.2678` n `27`; metal avg `0.4304` n `21`; unknown avg `8.3299` n `1006`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0498`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0454`, n `668`, weak_sample_signal
