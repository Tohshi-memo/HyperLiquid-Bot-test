# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T15:07:36.919575+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5318` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4676` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `-0.3267` n `240`; crypto_major avg `-0.3` n `8`; equity avg `-0.0674` n `198`; fx avg `-0.0116` n `6`; index avg `-0.0059` n `27`; metal avg `0.003` n `21`; unknown avg `0.9368` n `1356`
- 1h: commodity avg `-0.0206` n `13`; crypto_alt avg `-0.817` n `240`; crypto_major avg `-0.8947` n `8`; equity avg `-0.254` n `198`; fx avg `0.0004` n `6`; index avg `-0.03` n `27`; metal avg `0.0091` n `21`; unknown avg `18.7467` n `1358`
- 4h: commodity avg `0.2196` n `13`; crypto_alt avg `-1.5755` n `240`; crypto_major avg `-1.5057` n `8`; equity avg `-0.3264` n `198`; fx avg `-0.0207` n `6`; index avg `-0.0381` n `27`; metal avg `0.0261` n `21`; unknown avg `2.9961` n `1338`
- 24h: commodity avg `0.0344` n `13`; crypto_alt avg `-0.9697` n `240`; crypto_major avg `-0.693` n `8`; equity avg `-0.7687` n `198`; fx avg `-0.0731` n `6`; index avg `-0.128` n `27`; metal avg `-0.0993` n `21`; unknown avg `3.4051` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
