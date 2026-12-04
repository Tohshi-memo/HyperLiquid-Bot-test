# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T00:07:33.089078+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.7114` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.5286` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.0024` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.2894` n `240`; crypto_major avg `-0.3249` n `8`; equity avg `-0.1655` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0228` n `27`; metal avg `-0.011` n `21`; unknown avg `0.206` n `1235`
- 1h: commodity avg `-0.0169` n `13`; crypto_alt avg `-0.5957` n `240`; crypto_major avg `-0.7859` n `8`; equity avg `-0.1959` n `169`; fx avg `-0.0452` n `6`; index avg `-0.0514` n `27`; metal avg `-0.0275` n `21`; unknown avg `0.0545` n `1241`
- 4h: commodity avg `-0.0157` n `13`; crypto_alt avg `1.9874` n `240`; crypto_major avg `2.5129` n `8`; equity avg `0.5105` n `169`; fx avg `-0.0271` n `6`; index avg `0.0165` n `27`; metal avg `-0.1985` n `21`; unknown avg `255.8121` n `1231`
- 24h: commodity avg `-0.4087` n `13`; crypto_alt avg `-1.9802` n `240`; crypto_major avg `-3.9164` n `8`; equity avg `3.5445` n `169`; fx avg `-0.1971` n `6`; index avg `0.3087` n `27`; metal avg `0.5262` n `21`; unknown avg `17.1333` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0522`, n `668`, weak_sample_signal
