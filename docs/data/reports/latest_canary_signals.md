# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T03:37:32.798964+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8505` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5795` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `0.2031` n `240`; crypto_major avg `0.2095` n `8`; equity avg `-0.0811` n `170`; fx avg `0.0` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0077` n `21`; unknown avg `0.0003` n `1278`
- 1h: commodity avg `0.0195` n `13`; crypto_alt avg `-0.0123` n `240`; crypto_major avg `-0.1361` n `8`; equity avg `-0.0223` n `170`; fx avg `0.0016` n `6`; index avg `0.0014` n `27`; metal avg `-0.003` n `21`; unknown avg `-0.3407` n `1258`
- 4h: commodity avg `0.0002` n `13`; crypto_alt avg `1.4972` n `240`; crypto_major avg `1.8907` n `8`; equity avg `0.3112` n `170`; fx avg `0.0088` n `6`; index avg `0.0171` n `27`; metal avg `0.0402` n `21`; unknown avg `1.6413` n `1247`
- 24h: commodity avg `-0.0437` n `13`; crypto_alt avg `3.4359` n `240`; crypto_major avg `5.3768` n `8`; equity avg `3.6182` n `170`; fx avg `0.0` n `6`; index avg `0.2915` n `27`; metal avg `0.0664` n `21`; unknown avg `213.2401` n `959`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
