# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T04:52:26.320280+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1161` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.8853` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6879` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0389` n `13`; crypto_alt avg `-0.2829` n `240`; crypto_major avg `-0.4609` n `8`; equity avg `-0.3703` n `169`; fx avg `-0.0055` n `6`; index avg `-0.0371` n `27`; metal avg `-0.0791` n `21`; unknown avg `39.6585` n `1267`
- 1h: commodity avg `-0.0579` n `13`; crypto_alt avg `-0.4434` n `240`; crypto_major avg `-0.9639` n `8`; equity avg `-0.1877` n `169`; fx avg `-0.0232` n `6`; index avg `-0.0195` n `27`; metal avg `-0.1341` n `21`; unknown avg `0.2055` n `1239`
- 4h: commodity avg `-0.1891` n `13`; crypto_alt avg `-1.1646` n `240`; crypto_major avg `-2.3052` n `8`; equity avg `-3.2946` n `169`; fx avg `0.0154` n `6`; index avg `-0.4199` n `27`; metal avg `-0.6173` n `21`; unknown avg `13.006` n `1225`
- 24h: commodity avg `-0.5052` n `13`; crypto_alt avg `-3.808` n `240`; crypto_major avg `-5.4111` n `8`; equity avg `-1.6175` n `169`; fx avg `-0.0455` n `6`; index avg `-0.2884` n `27`; metal avg `-0.4398` n `21`; unknown avg `416.0242` n `1012`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
