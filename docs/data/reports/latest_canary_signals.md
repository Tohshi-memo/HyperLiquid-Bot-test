# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T15:52:35.459451+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.8065` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.7853` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.1323` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.0305` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.6647` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0314` n `13`; crypto_alt avg `0.0459` n `240`; crypto_major avg `0.4974` n `8`; equity avg `0.3541` n `168`; fx avg `0.0105` n `6`; index avg `0.0156` n `27`; metal avg `-0.0238` n `21`; unknown avg `0.8742` n `1266`
- 1h: commodity avg `0.0143` n `13`; crypto_alt avg `0.998` n `240`; crypto_major avg `2.0448` n `8`; equity avg `0.9093` n `168`; fx avg `0.0283` n `6`; index avg `0.0585` n `27`; metal avg `-0.0875` n `21`; unknown avg `7.9359` n `1250`
- 4h: commodity avg `-0.0271` n `13`; crypto_alt avg `3.3584` n `240`; crypto_major avg `3.7582` n `8`; equity avg `2.0935` n `168`; fx avg `-0.0175` n `6`; index avg `0.1605` n `27`; metal avg `-0.0483` n `21`; unknown avg `8.0132` n `1235`
- 24h: commodity avg `-0.5257` n `13`; crypto_alt avg `-1.4654` n `240`; crypto_major avg `-4.1911` n `8`; equity avg `2.6094` n `168`; fx avg `-0.1927` n `6`; index avg `0.1855` n `27`; metal avg `0.61` n `21`; unknown avg `264.2794` n `1005`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0499`, n `668`, weak_sample_signal
